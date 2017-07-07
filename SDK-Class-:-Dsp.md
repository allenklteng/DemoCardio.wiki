# SDK - Dsp Class

It provides the blood pressure calculation in SDK.

In order to provide accurate blood pressure calculation, the basic user information has to be set into DSP via **SetUserInfo()**, **SetMeasInfo()**, and **SetInitValue()** APIs, and just call **Start()** to start the DSP.

When the measurement is done, just call **Stop()** to stop the DSP.

During the measurement, the measured ADC codes from BLE device is set into **Execute()**, and the DSP will do calculation immediately. The bio-signal information, such as blood pressure and heart rate, can be read via series of APIs like **GetSbp()**, **GetDbp()**, and **GetHeartRate()** after executing **UpdateView()** with a specified time window. Or, you can just implement the **OnSendBPInfoEvent** interface to receive the bio-signal information every second.

It is suggested to start DSP before sending START command to BLE device, and stop DSP after sending STOP command to BLE device.

## Interface

### OnSendBPInfoEvent.OnSendBPInfo(float fAccumulateTime, float fAvgSbp, float fAvgDbp, float fAvgBpm, float fAvgPtt)

Implement this function to receive the bio-signal information from DSP every second.

**Parameters**
* fAccumulateTime

  Cumulative measurement time from start. Unit in ms.

* fAvgSbp

  Average systolic blood pressure. Unit in mmHg. A negative value means the systolic blood pressure is not available.

* fAvgDbp

  Average diastolic blood pressure. Unit in mmHg. A negative value means the diastolic blood pressure is not available.

* fAvgBpm

  Average heart rate. Unit in bpm. A negative value means the heart rate is not available.

* fAvgPtt

  Average pulse transmit time between ECG R-peak and PPG peak. Unit in ms. A negative value means the pulse transmit time is not available.

## Public Constructor

### public Dsp(Activity activity, String strNetFilePath, String strDeveloper, OnSendBPInfoEvent callBacks)

Create a Dsp object for bio-signal information calculation.

**Parameters**
* activity

  The activity in which the DSP module should run. 
  This value must never be _null_.

* strNetFilePath

  The storage path for DSP to save the NET file for blood pressure calculation.
  The DSP will create two NET files, one is embedded in the SDK, and the other one is downloaded from the VitalSigns server.

* strDeveloper

  The develop key from the [VitalSigns Developer](http://www.vsigntek.com/developer/) website.

* callBacks

  Implemented OnSendBPInfoEvent interface, which is used to receive the bio-signal information every second.

**Example**

    DSP = new Dsp((Activity)context,
                  context.getExternalFilesDir(null).getPath(),
                  context.getString(R.string.package_identity),
                  mOnSendBPInfoEvent);

## Methods

### boolean BPStable()

Check the measured blood pressure is stable or not.

**Example**

    /// [AT-PM] : Check the measurement is stable ; 10/25/2016
    if(DSP.BPStable())
    {
      StableCnt ++;
      if(StableCnt >= STABLE_COUNT)
      {
        /// [AT-PM] : Auto stop the measurement if stable ; 10/25/2016
        AutoStopHandler = null;
        AutoStopHandler = new Handler();
        AutoStopHandler.postDelayed(autoStopProc, 0);
      }
    }
    else
    {
      StableCnt = 0;
    }

### int Execute(float [] fEcgRaw, float [] fPpgRaw)

Execute the DSP to calculate bio-signal.

**Parameters**
* fEcgRaw

  ECG raw code array

* fPpgRaw

  PPG raw code array

**Example**

    nSize = queueData.size();
    if(nSize >= 2)
    {
      Executing = true;

      fEcgDatas = null;
      fEcgDatas = new float[nSize / 2];
      fPpgDatas = null;
      fPpgDatas = new float[nSize / 2];
      nIdx = 0;
      while(nIdx < (nSize / 2))
      {
        fEcgDatas[nIdx] = queueData.poll();
        fPpgDatas[nIdx] = queueData.poll() * (-1);
        nIdx ++;
      }

      DSP.Execute(fEcgDatas, fPpgDatas);
      Log.d(LOG_TAG, "Run " + Integer.toString(fEcgDatas.length) + " ECG and " + Integer.toString(fPpgDatas.length) + " PPG");

      Executing = false;
    }
