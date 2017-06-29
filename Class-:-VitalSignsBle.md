# VitalSignsBle class

Used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

## Interfaces

In DemoCardio project, it has one interface, called BleEvent, which has two functions to be implemented, onDisconnect() and onConnect().

### void onDisconnect()

This interface function is called when any disconnecting event is received from SDK, such as
* bleConnectionLost,
* bleGattState,
* bleTransmitTimeout, and
* bleAckError.

The detail information of above event will be discussed in the Interface:BleCmdService.OnServiceListener section.

### void onConnect()

This interface function is called when bleReadyToGetData event is received from SDK. The detail information about this event will be discussed in the Interface:BleCmdService.OnServiceListener section.

## Public Constructor

### VitalSignsBle(@NotNull Context context, @NotNull BleEvent event)

Create a VitalSignsBle that acts as a bridge between APP and SDK.

Parameters
* context

  The context in which the BLE module should run. 
  This value must never be _null_.

* event

  The callbacks of the VitalSignsBle, which contains the event of **onConnect()** and **onDisconnect()**. 
  This value must never be _null_.

## Methods

### void connect(String mac)

Connect to the remote device.

**Parameters**
* mac

  MAC address of the remote device to be connected with.

### void destroy()

Called when the VitalSignsBle has to be destroyed.
It has to be called when the VitalSignsBle been removed.

### void disconnect()

Disconnect the remote device.

### boolean isConnect()

It is used to check there is any connection established.

**Return**
Return _true_ if there is a connection established.

### int sampleRate()

Get the sample rate of the remote device.

**Return**
Return the sample rate in unit of samples per second.

### void start()

It is used to start the measurement of the remote device.

### void stop()

It is used to stop the measurement of the remote device
