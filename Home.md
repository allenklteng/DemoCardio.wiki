# Welcome to the DemoCardio wiki!

There are two major classes for the SDK, **VitalSignsBle** and **VitalSignsDsp**.

## [VitalSignsBle](https://github.com/allenklteng/DemoCardio/wiki/Class-:-VitalSignsBle)

It is used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

It takes over all the BLE connection related operation, and retrieves the data from BLE to **GlobalData.mBleIntDataQueue** for other process to read it.

## [VitalSignsDsp](https://github.com/allenklteng/DemoCardio/wiki/Class-:-VitalSignsDsp)

It is used to hook the DSP APIs in SDK.

It has three handlers to make the DSP work normally.

1. DspThreadHandler, where dspThreadRunnable is running on
2. UpdateResultHandler, where updateResultRunnable is running on
3. AutoStopHandler, where autoStopProc is running on

The data is read from **GlobalData.mBleIntDataQueue**, which is registered in **VitalSignsBle** to receive the data from BLE.

## [SDK Class : Dsp](https://github.com/allenklteng/DemoCardio/wiki/SDK-Class-:-Dsp)

It provides the blood pressure calculation in SDK.

In order to provide accurate blood pressure calculation, the basic user information has to be set into DSP via SetUserInfo(), SetMeasInfo(), and SetInitValue() APIs, and just call Start() to start the DSP.

When the measurement is done, just call Stop() to stop the DSP.

During the measurement, the measured ADC codes from BLE device is set into Execute(), and the DSP will do calculation immediately. The bio-signal information, such as blood pressure and heart rate, can be read via series of APIs like GetSbp(), GetDbp(), and GetHeartRate() after executing UpdateView() with a specified time window. Or, you can just implement the OnSendBPInfoEvent interface to receive the bio-signal information every second.

It is suggested to start DSP before sending START command to BLE device, and stop DSP after sending STOP command to BLE device.
