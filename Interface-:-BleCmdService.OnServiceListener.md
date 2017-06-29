# BleCmdService.OnServiceListener

This callback contains all events from BLE module in SDK.

## Methods

### void chartNumberConfig(int channelNumber, int vref, int[] adcGain)

### void pedometerData(int cnt, ArrayList<BlePedometerData> pedometerDatas)

### void bleConnectionLost(String errorMsg)

### void bleReadyToGetData()

### void bleGattState()

### void bleOtaAck()

### void bleTransmitTimeout()

### void bleAckError(String errorMsg)

### void ackReceived(byte [] bDatas)

### void ackBleWatchSyncTime(boolean result)
