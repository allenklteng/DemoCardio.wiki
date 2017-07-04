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
