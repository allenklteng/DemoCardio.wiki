# VitalSignsDsp class

Used to hook the DSP APIs in SDK.

It has three handlers to make the DSP work normally.
1. **DspThreadHandler**, where **dspThreadRunnable** is running on
2. **UpdateResultHandler**, where **updateResultRunnable** is running on
3. **AutoStopHandler**, where **autoStopProc** is running on

### dspThreadRunnable

It is used to process the data received from device via BLE, where the data is transferred from the **GlobalData.mBleIntDataQueue**, which has to be registered to the BLE module of SDK. It employs a dead loop to process data until the **Stop()** is called.

Each element in the **GlobalData.mBleIntDataQueue** is an integer array, which is processed in the SDK. The first element of the array is ADC code of channel 1, and the second element of the array is ADC code of channel 2, and so on. The size of the array might not be a constant due to the BLE driver operation.

In **dspThreadRunnable**, it dispatches the integer array from **GlobalData.mBleIntDataQueue** into two arrays, one for ECG, and the other one is PPG. After that, it puts these two array into **DSP.Execute()** for calculating blood pressure.

The calculation result of the DSP is not fetched in the thread, we fetch the result in the **updateResultRunnable** running on **UpdateResultHandler**.

### updateResultRunnable

It is used to fetch calculation result of the DSP and update to GUI every second. 

It also checks the blood pressure measurement is stable or not via **DSP.BPStable()**. If the blood pressure measurement is stable for 10 times, which also represents 10 seconds, it will start the **autoStopProc** running on **AutoStopHandler** to stop the measurement automatically.

### autoStopProc

It is used to send the measurement stopped due to the blood pressure measurement is table event to parent. The event is send via the **OnUpdateResult.onInterrupt().

## Interfaces

In DemoCardio project, it has one interface, called OnUpdateResult, which has two functions to be implemented, onUpdateResult() and onInterrupt().

**Example**

    @Override
    public void onUpdateResult(float fSbp, float fDbp, float fHR)
    {
      showBioSignal((int)fSbp, (int)fDbp, (int)fHR);
      Log.d(LOG_TAG, "SBP = " + Float.toString(fSbp) + ", DBP = " + Float.toString(fDbp) + ", HR = " + Float.toString(fHR));
    }

    @Override
    public void onInterrupt()
    {
      stop();
    }

### void onUpdateResult()

This interface function is called in **updateResultRunnable** in **UpdateResultHandler** every second.

### void onInterrupt()

This interface function is called in **autoStopProc** in **AutoStopHandler** if the blood pressure measurement is stable, which is checked in **updateResultRunnable** in **UpdateResultHandler**.

## Public Constructor

### public VitalSignsDsp(Context context)

Create a VitalSignsDspthat acts as a bridge between APP and SDK.

**Parameters**
* context

  The context in which the DSP module should run. 
  This value must never be _null_.

**Example**

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_main);
      Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
      setSupportActionBar(toolbar);

      FabStart = (FloatingActionButton)findViewById(R.id.fab);
      FabStart.setOnClickListener(onClickListenerFab);

      setFont();
      setTextSize();
      showBioSignal(0, 0, 0);

      if(GlobalData.requestPermissionForAndroidM(this))
      {
        initBle();
        Log.d(LOG_TAG, "scanBle @ onCreate()");

        VSDsp = new VitalSignsDsp(MainActivity.this);
      }
    }

## Methods

### boolean Start()

Start the DSP for measurement.

In this function, it will do following things.
1. Check the JNI is available. The JNI might be not available if the SDK authorization failed.
2. Start DSP for measurement.
3. Start two handlers, **DspThreadHandler** and **UpdateResultHandler**.
4. Send BLE STARTcommand to device

**Example**

    private boolean start()
    {
      /// [AT-PM] : Start the measurement ; 10/24/2016
      if(VSDsp == null)
      {
        Log.d(LOG_TAG, "VSDsp == null");
        return (false);
      }
      if(!VSDsp.Start())
      {
        Log.d(LOG_TAG, "VSDsp.Start() == false");
        return (false);
      }

      GlobalData.Recording = true;

      FabStart.setImageDrawable(ContextCompat.getDrawable(getApplicationContext(), android.R.drawable.ic_media_pause));
      return (true);
   }

### void Stop()

Stop the DSP measurement routine.

In this function, following things have been done,
1. Stop the **UpdateResultHandler**, which is used to update measurement result to GUI
2. Stop the **DspThreadHandler**, which is used to process the data received from BLE.
3. Send BLE STOP command to device.
4. Stop the DSP operation

**Example**

    private void stop()
    {
      /// [AT-PM] : Stop the measurement ; 10/24/2016
      if(VSDsp == null)
      {
        return;
      }
      VSDsp.Stop();

      GlobalData.Recording = false;

      runOnUiThread(new Runnable()
      {
        @Override
        public void run()
        {
          FabStart.setImageDrawable(ContextCompat.getDrawable(getApplicationContext(), android.R.drawable.ic_media_play));
        }
      });
    }

### float getEndTime()

Get the total measurement time in DSP in ms.

**Return Value**

Return the total measurement time in ms.

**Example**

    /// [AT-PM] : Get total record time ; 07/20/2017
    float fEndTime = dsp.getEndTime();

### int updateView(float start, float end, CODE_TYPE type)

Ask DSP to prepare all data, such as heart rate, blood pressure, and waveform specified by _type_, within the window, started from _start_ and ended at _end_.

**Parameters**
* start

  Start time of the window, unit in ms.

* end

  End time of the window, unit in ms.

* type

  Type of the waveform to be output. There are three options can be selected.

  * CODE_TYPE.RAW

    It outputs the waveform without and filter, but it is not the raw code from VitalSigns Watch. The raw code from VitalSigns Watch is sampled by 500Hz, and the "raw" waveform output is down sampled to 250Hz.

  * CODE_TYPE.STANDARD

    It outputs the waveform with a standard filter settings, which removes the DC drift and keeps most ECG and PPG characteristics.

  * CODE_TYPE.POWERFUL

    It outputs the waveform with a powerful filter settings for PTT detection. As the consequence, most ECG and PPG characteristics are removed except necessary for PTT detection, such as R-wave in ECG and peak of PPG.

**Return Value**

Return the total data count of the ECG/PPG waveform.

**Example**

    /// [AT-PM] : Update view ; 07/20/2017
    int cnt = dsp.updateView(fStartTime, fStartTime + UPDATE_WINDOW, CODE_TYPE.STANDARD);

### float [] getEcg(int idx)

Get the data point of the ECG waveform with a specified index.

**Parameters**
* idx

  Data index of the ECG waveform.

**Return Value**

Array of the ECG waveform.
The first element of the array is the time of the data point, unit in ms, and the second one is the ADC code.

**Example**

    int idx = 0;
    while(idx < cnt)
    {
      arrayEcg.add(dsp.getEcg(idx));
      arrayPpg.add(dsp.getPpg(idx));
      idx ++;
    }

### float [] getPpg(int idx)

Get the data point of the PPG waveform with a specified index.

**Parameters**
* idx

  Data index of the PPG waveform.

**Return Value**

Array of the PPG waveform.
The first element of the array is the time of the data point, unit in ms, and the second one is the ADC code.

**Example**

    int idx = 0;
    while(idx < cnt)
    {
      arrayEcg.add(dsp.getEcg(idx));
      arrayPpg.add(dsp.getPpg(idx));
      idx ++;
    }
