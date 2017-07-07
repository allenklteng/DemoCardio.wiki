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

**Return Value**
The return value indicate the waveform of ECG and PPG is stable or not. If the returned value is 0, the ECG and PPG waveform are good, or bad.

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

### float GetDbp()

Get diastolic blood pressure.

**Return Value**
Returns the diastolic blood pressure unit in mmHg.

**Example**

    /// [AT-PM] : Callback to update information ; 10/25/2016
    OnUpdateResultCallback.onUpdateResult(DSP.GetSbp(), DSP.GetDbp(), DSP.GetHeartRate());

### float GetEndTime()

Get current accumulative time in DSP from start measurement.

**Return Value**
Returns the cumulative time unit in ms.

**Example**
    /// [AT-PM] : Update the view ; 10/25/2016
    fEndTime = DSP.GetEndTime();
    fStartTime = fEndTime > UPDATE_VIEW_WINDOW ? fEndTime - UPDATE_VIEW_WINDOW : fEndTime;
    Log.d(LOG_TAG, "UpdateView(" + Float.toString(fStartTime) + ", " + Float.toString(fEndTime) + ")");
    DSP.UpdateView(fStartTime, fEndTime, UI_CODE_TYPE_STANDARD);

### float GetHeartRate()

Get heart rate.

**Return Value**
Returns the heart rate unit in bpm.

**Example**

    /// [AT-PM] : Callback to update information ; 10/25/2016
    OnUpdateResultCallback.onUpdateResult(DSP.GetSbp(), DSP.GetDbp(), DSP.GetHeartRate());

### float GetSbp()

Get systolic blood pressure.

**Return Value**
Returns the systolic blood pressure unit in mmHg.

**Example**

    /// [AT-PM] : Callback to update information ; 10/25/2016
    OnUpdateResultCallback.onUpdateResult(DSP.GetSbp(), DSP.GetDbp(), DSP.GetHeartRate());

### boolean IsJniAvailable()

Check the DSP is initialized successfully or not. 
Generally speaking, the major reason of DSP initialization fail might be your developer key is not valid.

**Return Value**
"true" if DSP is initialized successfully, or "false".

**Example**

    /// [AT-PM] : Check DSP is available ; 10/25/2016
    if(!DSP.IsJniAvailable())
    {
      Log.d(LOG_TAG, "DSP.IsJniAvailable() == false");
      return (false);
    }

### void ResetDspInfo()

Reset the DSP information.
It has to be called before a fresh measurement is started.

**Example**

    private boolean startDsp()
    {
      boolean bRtn;

      DSP.ResetDspInfo();

      /// [AT-PM] : Set basic user information ; 10/25/2016
      DSP.SetUserInfo((float)(Utility.GetYear() - 1982),      ///< [AT-PM] : User birth year ; 10/25/2016
                      true,                                   ///< [AT-PM] : true = MALE, false = FEMALE ; 10/25/2016
                      173.0f,                                 ///< [AT-PM] : User height in cm ; 10/25/2016
                      76.0f,                                  ///< [AT-PM] : User weight in kg ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has diabetes ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has hypertension ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has peripheral vascular diseases ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has stroke ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has arrhythmia ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has heart failure ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has chronic kidney disease ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user has high cholesterol ; 10/25/2016
                      false,                                  ///< [AT-PM] : true if user does smokes ; 10/25/2016
                      false                                   ///< [AT-PM] : true if user does drink ; 10/25/2016
                      );

      /// [AT-PM] : Set measurement information ; 10/25/2016
      DSP.SetMeasInfo((float)Utility.GetHour(),     ///< [AT-PM] : Hour of a day when measurement executed ; 10/25/2016
                      25.0f,                        ///< [AT-PM] : Ambient temperature in oC when measurement executed ; 10/25/2016
                      true,                         ///< [AT-PM] : true if using left wristband is at left hand ; 10/25/2016
                      Constant.MEAS_POSITION_SIT    ///< [AT-PM] : Position during measurement ; 10/25/2016
                      );

      /// [AT-PM] : Set initial value ; 10/25/2016
      DSP.SetInitValue(-1.0f, -1.0f, -1.0f, -1.0f);

      /// [AT-PM] : Start the DSP ; 10/25/2016
      bRtn = DSP.Start(GlobalData.BleControl.sampleRate(), DEV_TYPE_BLE_WATCH);
      return (bRtn);
    }

### void SetInitValue(float fPtt, float fSbp, float fDbp, float fHR)

Set the initial value of bio-signal.
A proper value would help to DSP to converge to a stable value, which would shorten the measurement time.

**Parameters**
* fPtt

  Pulse transmit time. Unit in ms. 
  Set to -1 to use the default value of DSP.

* fSbp

  Systolic blood pressure. Unit in mmHg. 
  Set to -1 to use the default value of DSP.

* fDbp

  Diastolic blood pressure. Unit in mmHg. 
  Set to -1 to use the default value of DSP.

* fHR

  Heart rate. Unit in bpm. 
  Set to -1 to use the default value of DSP.

**Example**

    /// [AT-PM] : Set initial value ; 10/25/2016
    DSP.SetInitValue(-1.0f, -1.0f, -1.0f, -1.0f);

### void SetMeasInfo(float fMeasHour, float fAmbientT, boolean bLeftHand, byte bPosition)

Set the information about the moment of the measurement.
It is important for DSP to calculate blood pressure.

**Parameters**
* fMeasHour

  Hour of a day when measurement is taken. In 24 hours format.

* fAmbientT

  Ambient temperature when measurement is taken. Unit in degree-C.

* bLeftHand

  Set "true" if the device is placed on the left hand side, or "false".

* bPosition

  Set the position of the patient is STAND, SIT, or LAY-DOWN.
  It only takes **Constant.MEAS_POSITION_SIT** as SIT, **Constant.MEAS_POSITION_STAND** as STAND, and **Constant.MEAS_POSITION_LAYDOWN** as LAY-DOWN.

**Example**

    /// [AT-PM] : Set measurement information ; 10/25/2016
    DSP.SetMeasInfo((float)Utility.GetHour(),     ///< [AT-PM] : Hour of a day when measurement executed ; 10/25/2016
                    25.0f,                        ///< [AT-PM] : Ambient temperature in oC when measurement executed ; 10/25/2016
                    true,                         ///< [AT-PM] : true if using left wristband is at left hand ; 10/25/2016
                    Constant.MEAS_POSITION_SIT    ///< [AT-PM] : Position during measurement ; 10/25/2016
                    );

### void SetUserInfo(float fMeasAge, boolean bMale, float fHeight, float fWeight, boolean bDiabetes,
                     boolean bHypertension, boolean bPeripheralVascularDisease, boolean bStroke,
                     boolean bArrhythmia, boolean bHeartFailure, boolean bChronicKidneyDisease,
                     boolean bHighCholesterol, boolean bSmokes, boolean bDrink)

Set the basic user information for the DSP to predict blood pressure.

**Parameters**
* fMeasAge

  Age of the patient when measurement is taken.

* bMale

  Gender of the patient. "true" for male, or "false".

* fHeight

  Height of the patient when measurement is taken. Unit in cm.

* fWeight

  Weight of the patient when measurement is taken. Unit in kg.

* bDiabetes

  "true" if patient has diabetes medical record, or "false".

* bHypertension

  "true" if patient has hypertension medical record, or "false".

* bPeripheralVascularDisease

  "true" if patient has peripheral vascular disease medical record, or "false".

* bStroke

  "true" if patient has stroke medical record, or "false".

* bArrhythmia

  "true" if patient has arrhythmia medical record, or "false".

* bHeartFailure

  "true" if patient has heart failure medical record, or "false".

* bChonicKidneyDisease

  "true" if patient has chronic kidney disease medical record, or "false".

* bHighCholesterol

  "true" if patient has high cholesterol medical record, or "false".

* bSmokes

  "true" if patient has habit of smoking, or "false".

* bDrink

  "true" if patient has habit of drink alcohol, or "false".

**Example**

    /// [AT-PM] : Set basic user information ; 10/25/2016
    DSP.SetUserInfo((float)(Utility.GetYear() - 1982),      ///< [AT-PM] : User birth year ; 10/25/2016
                    true,                                   ///< [AT-PM] : true = MALE, false = FEMALE ; 10/25/2016
                    173.0f,                                 ///< [AT-PM] : User height in cm ; 10/25/2016
                    76.0f,                                  ///< [AT-PM] : User weight in kg ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has diabetes ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has hypertension ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has peripheral vascular diseases ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has stroke ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has arrhythmia ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has heart failure ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has chronic kidney disease ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user has high cholesterol ; 10/25/2016
                    false,                                  ///< [AT-PM] : true if user does smokes ; 10/25/2016
                    false                                   ///< [AT-PM] : true if user does drink ; 10/25/2016
                    );

### boolean Start(int nSampleRate, int nDeviceType)

Start the DSP for blood pressure measurement.

**Parameters**
* nSampleRate

  Sample rate of the device. Unit in Hz.

* nDeviceType

  Device type of the device. 
  No matter the employed device is VitalSigns Health Monitor Wristband or VitalSigns Pointer Watch, it has to be assigned as **DEV_TYPE_BLE_WATCH**.

**Example**

    /// [AT-PM] : Start the DSP ; 10/25/2016
    bRtn = DSP.Start(GlobalData.BleControl.sampleRate(), DEV_TYPE_BLE_WATCH);
    return (bRtn);

### void Stop()

Stop the DSP operation.

**Example**

    /// [AT-PM] : Stop DSP ; 10/25/2016
    DSP.Stop();

### int UpdateView(float fStartTime, float fEndTime, int nCodeType)

Update the bio-signal information with a specified time window.
It can be used to review the measured data.

**Parameters**
* fStartTime

  Start time of the specified time window. Unit in ms.

* fEndTime

  End time of the specified time window. Unit in ms.

* nCodeType

  Type of the ECG and PPG waveform.
  There are three options available, UI_CODE_TYPE_POWERFUL, UI_CODE_TYPE_STANDARD, and UI_CODE_TYPE_RAW.
  * UI_CODE_TYPE_POWERFUL

    Waveform used for PTT detection.

  * UI_CODE_TYPE_STANDARD

    Waveform keeping the characteristics of ECG and PPG.

  * UI_CODE_TYPE_RAW

    Raw code received from the BLE device.

**Return Value**
Data point count of the ECG and PPG waveform in the window. 
"0" means there is no information available.

**Example**

    /// [AT-PM] : Update the view ; 10/25/2016
    fEndTime = DSP.GetEndTime();
    fStartTime = fEndTime > UPDATE_VIEW_WINDOW ? fEndTime - UPDATE_VIEW_WINDOW : fEndTime;
    Log.d(LOG_TAG, "UpdateView(" + Float.toString(fStartTime) + ", " + Float.toString(fEndTime) + ")");
    DSP.UpdateView(fStartTime, fEndTime, UI_CODE_TYPE_STANDARD);

## Attributes ##

### int Version

DSP version.
