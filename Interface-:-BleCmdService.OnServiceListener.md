# BleCmdService.OnServiceListener

This callback contains all events from BLE module in SDK.

## Methods

### void chartNumberConfig(int i, int i1, int[] ints)

Return the basic information about the remote device after connection is established.

**Parameters**
* i

  Channel counts of the remote device.
* i1

  Reference voltage of the remote device in mV.
* ints

  Integer array of ADC gain settings of the remote device.

### void pedometerData(int i, ArrayList<BlePedometerData> arrayList)

Returns the pedometer data from the remote device.

**Parameter**
* i

  All data count in the BLE device.
  This value has to be larger or equal to the size of _arrayList_ due to SDK might not be able to fetch all data from the remote device in a short time
  The procedure to fetch pedometer data from the remote device might be interrupted by the start measurement command.

* arrayList

  Array list of BlePedometerData object, which contains all the information of pedometer.

### void sleepData(int i, int i1, ArrayList<BleSleepData> arrayList)

Returns the sleep monitor data from the remote device.

**Parameters**
* i

  Total data count in the remote device.
  This value has to be larger or equal to the size of _arrayList_ due to the SDK might not be able to fetch all data from the remote device in a short time.
  The procedure to fetch pedometer data from the remote device might be interrupted by the start measurement command.

* i1

  Total day count of the sleep data includes.
  This value includes today.

* arrayList

  Array list of BleSleepData object, which contains all the information of sleep monitor.

### void bleConnectionLost(String s)

It is received if BLE connection is lost unexpectedly.

**Parameter**
* s

  Error message causes the bleConnectionLost event.

### void bleReadyToGetData()

It is received if BLE connection is established successfully.

### void bleGattState()

It is received if BLE connection is disconnected from GATT server.

### void bleOtaAck()

It is received after the OTA command is send and processed by the remote device successfully.

### void bleTransmitTimeout()

It is received if there is no data received in 2 seconds during the measurement.

### void bleAckError(String s)

It is received if unexpected value is returned from the remote device.

### void ackReceived(byte [] bytes)

It is received when any data received from the remote device if it is not in measurement mode.

### void ackBleWatchSyncTime(boolean b)

It is received if the date and time synchronizing process if finished.

**Parameter**
* b

  _true_ if the process is success, or _false_.

### void ackTimeGet(int i, int i1, int i2)

It is used to return the current time information of the remote device.

**Parameter**
* i

  Hour of the day from the remote device in 24-hour format.

* i1

  Minute from the remote device.

* i2

  Second from the remote device.

### void ackTimeCali(boolean b)

It is used to return the status of time calibration on the remote device.

**Parameter**
* b

  _true_ if the time calibration is executed successfully, or _false_.

### void ackSwitchGet(BleSwitchData bleSwitchData)

It is used to return the BleSwitchData from the remote device.
It is useless in cardio relative products.

**Parameter**
* bleSwitchData

  BleSwitchData object, which contains all information of switch.

### void ackSwitchCnt(int i)

It is used to return the available switch data count from the remote device.
It is useless in cardio relative products.

**Parameter**
* i

  Available switch data count from the remote device.

### void ackAlertGet(BleAlertData bleAlertData)

It is used to return the BleAlertData from the remote device.

**Parameter**
* bleAlertData

  BleAlertData object, which contains all information of alert.
