# VitalSignsBle class

Used to hook the BLE APIs in SDK.

It implements all the callbacks of BLE service in SDK, such as "bleConnectionLost()", "bleReadyToGetData()", and "bleTransmitTimeout()", etc..

## Interfaces

In DemoCardio project, it has one interface, called BleEvent, which has two functions to be implemented, onDisconnect() and onConnect().

**Example**

    private VitalSignsBle.BleEvent mBleEvent = new VitalSignsBle.BleEvent()
    {
      @Override
      public void onDisconnect()
      {
        Log.d(LOG_TAG, "onDisconnect()");
        stop();

        GlobalData.BleControl.disconnect();
      }

      @Override
      public void onConnect()
      {
        Log.d(LOG_TAG, "onConnect()");
      }
    };

### void onDisconnect()

This interface function is called when any disconnecting event is received from SDK, such as
* bleConnectionLost,
* bleGattState,
* bleTransmitTimeout, and
* bleAckError.

The detail information of above event will be discussed in the [Interface:BleCmdService.OnServiceListener](https://github.com/allenklteng/DemoCardio/wiki/Interface-:-BleCmdService.OnServiceListener) page.

### void onConnect()

This interface function is called when bleReadyToGetData event is received from SDK. The detail information about this event will be discussed in the [Interface:BleCmdService.OnServiceListener](https://github.com/allenklteng/DemoCardio/wiki/Interface-:-BleCmdService.OnServiceListener) page.

## Public Constructor

### VitalSignsBle(@NotNull Context context, @NotNull BleEvent event)

Create a VitalSignsBle that acts as a bridge between APP and SDK.

Be notice, the **GlobalData.mBleIntDataQueue** is used as an argument of **mBleService.Initialize**. It means that the **GlobalData.mBleIntDataQueue** is registered as a data queue to receiving the data received from BLE, and the DSP or other process can get the data from this queue. Remember, the **GlobalData.mBleIntDataQueue** is a BlockingQueue, which means once the data is "poll out", and it will not existed in the queue any more.

**Parameters**
* context

  The context in which the BLE module should run. 
  This value must never be _null_.

* event

  The callbacks of the VitalSignsBle, which contains the event of **onConnect()** and **onDisconnect()**. 
  This value must never be _null_.

**Example**

    private void initBle()
    {
      GlobalData.BleControl = new VitalSignsBle(MainActivity.this, mBleEvent);
    }

## Methods

### void connect(String mac)

Connect to the remote device.

**Parameters**
* mac

  MAC address of the remote device to be connected with.

**Example**

    public void onBleDeviceSelected(String bleDeviceAddress)
    {
      if(bleDeviceAddress == null)
      {
        /// [AT-PM] : Re-scan the BLE device ; 10/24/2016
        Log.d(LOG_TAG, "No device selected");
        return;
      }

      /// [AT-PM] : Connect BLE device ; 10/24/2016
      GlobalData.BleControl.connect(bleDeviceAddress);
    }

### void destroy()

Called when the VitalSignsBle has to be destroyed.
It has to be called when the VitalSignsBle been removed.

**Example**

    @Override
    protected void onDestroy()
    {
      super.onDestroy();

      if(GlobalData.BleControl != null)
      {
        GlobalData.BleControl.destroy();
      }
    }

### void disconnect()

Disconnect the remote device.

**Example**

    @Override
    public boolean onOptionsItemSelected(MenuItem item)
    {
      // Handle action bar item clicks here. The action bar will
      // automatically handle clicks on the Home/Up button, so long
      // as you specify a parent activity in AndroidManifest.xml.
      int id = item.getItemId();

      //noinspection SimplifiableIfStatement
      if(id == R.id.action_scan_ble_device)
      {
        if(GlobalData.requestPermissionForAndroidM(this))
        {
          Log.d(LOG_TAG, "scanBle @ onOptionsItemSelected()");
          scanBle();
        }
        return (true);
      }
      if(id == R.id.action_disconnect)
      {
        GlobalData.BleControl.disconnect();
      }

      return super.onOptionsItemSelected(item);
    }

### boolean isConnect()

It is used to check there is any connection established.

**Return**
Return _true_ if there is a connection established.

**Example**

    /// [AT-PM] : Check connected ; 06/16/2017
    if(!GlobalData.BleControl.isConnect())
    {
      Snackbar.make(view, "Blood pressure measurement -> STOPPED", Snackbar.LENGTH_LONG)
              .setAction("Action", null)
              .show();
      return;
    }

### int sampleRate()

Get the sample rate of the remote device.

**Return**
Return the sample rate in unit of samples per second.

**Example**

    /// [AT-PM] : Start the DSP ; 10/25/2016
    bRtn = DSP.Start(GlobalData.BleControl.sampleRate(), DEV_TYPE_BLE_WATCH);
    return (bRtn);

### void start()

It is used to start the measurement of the remote device.

**Example**

    DspThread = new HandlerThread("DSP Thread", Process.THREAD_PRIORITY_BACKGROUND);
    DspThread.start();
    DspThreadHandler = null;
    DspThreadHandler = new Handler(DspThread.getLooper());
    DspThreadHandler.postDelayed(dspThreadRunnable, CAPTURE_BLE_INIT_TIME);
    UpdateResultHandler = null;
    UpdateResultHandler = new Handler();
    UpdateResultHandler.postDelayed(updateResultRunnable, UPDATE_VIEW_INTERVAL);
    Running = true;
    StableCnt = 0;

    /// [AT-PM] : Start BLE ; 10/25/2016
    GlobalData.BleControl.start();

### void stop()

It is used to stop the measurement of the remote device

**Example**

    /// [AT-PM] : Stop BLE ; 10/25/2016
    GlobalData.BleControl.stop();

    /// [AT-PM] : Stop DSP ; 10/25/2016
    DSP.Stop();
