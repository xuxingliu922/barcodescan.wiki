**如何接收一维二维扫描数据How to receive one-dimensional two-dimensional scan data**

Android机器中默认的扫描数据通过两种方式输出 

1、英文键盘方式输出，扫描前，将输入法切换到英文键盘（空格键上有美国国旗图片），按下扫描按键，扫描结果自动录入到当前输入框 

2、自定义广播消息，接收扫描结果的广播消息，自行输入到软件中，方法如下： 



The default scan data for the Android machine is output in two ways

1, the English keyboard output, scan before the input method to switch to the English keyboard (the space bar on the US flag picture), press the scan button, the scan results are automatically entered into the current input box

2, custom broadcast messages, receive scan results of broadcast messages, their own input to the software, the method is as follows:
         




**声明广播接收类Declare the broadcast receiving class** 

`private ScanBroadcastReceiver scanBroadcastReceiver = null;`
         
**注册广播消息Register the broadcast message**

` if(scanBroadcastReceiver==null)
 {
 scanBroadcastReceiver = new ScanBroadcastReceiver();
 IntentFilter intentFilter = new IntentFilter();
 intentFilter.addAction("com.zkc.scancode");
 this.registerReceiver(scanBroadcastReceiver, intentFilter);
 }`


**广播消息类Broadcast message class**

` class ScanBroadcastReceiver extends BroadcastReceiver {
		@Override
		public void onReceive(Context context, Intent intent) {
			// TODO Auto-generated method stub
			String text = intent.getExtras().getString("code");
			Log.i("ScanBroadcastReceiver", "ScanBroadcastReceiver code:" + text);
			mComposing.append(text);
			commitTyped(getCurrentInputConnection());
			////keyDownUp(KeyEvent.KEYCODE_ENTER);
		}
	} `