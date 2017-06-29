# BleCmdService.OnServiceListener

This callback contains all events from BLE module in SDK.

## Methods

### void chartNumberConfig(int i, int i1, int[] ints)

Return the basic information about the remote device after connection is established.

**Parameters**

### void pedometerData(ArrayList<BlePedometerData> arrayList)

### void bleConnectionLost(String s)

### void bleReadyToGetData()

### void bleGattState()

### void bleOtaAck()

### void bleTransmitTimeout()

### void bleAckError(String s)

### void ackReceived(byte [] bytes)

### void ackBleWatchSyncTime(boolean b)
