```xml
<style name="AppTheme1" parent="Theme.AppCompat.Light.NoActionBar">
        <item name="android:windowBackground">@color/gray_2</item>
        <item name="windowActionModeOverlay">true</item>
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:alertDialogTheme">@style/AlertDialogCustom1</item>
        <item name="colorPrimary">#527da3</item>
        <item name="colorPrimaryDark">#426482</item>
        <item name="colorAccent">#4991cc</item>
        <item name="sendBtnImgColor">@android:color/white</item>
        <item name="sendBtnBgColor">@color/colorAccent</item>
        <item name="loaderColor">@color/colorAccent</item>
        <item name="dateBgColor">@android:color/black</item>
        <item name="dateTextColor">@android:color/white</item>
        <item name="outgoingChatBgColor">@android:color/holo_green_dark</item>
        <item name="outgoingChatTxtColor">@android:color/white</item>
        <item name="outgoingChatTxtLinkColor">@android:color/black</item>
        <item name="incomingChatBgColor">@android:color/white</item>
        <item name="incomingChatTxtColor">@android:color/black</item>
        <item name="incomingChatTxtLinkColor">@color/colorAccent</item>
        <item name="userTxtColor">@android:color/black</item>
        <item name="chatInputTxtColor">@android:color/black</item>
        <item name="chatInputTxtHintColor">#a8a8a8</item>
        <item name="android:editTextStyle">@style/App_EditTextStyle1</item>
        <item name="android:textColorPrimary">@color/white</item>
 </style>
```
This is the custom theme that you can see in sample app styles.xml and the necessary elements that you need to provide are mentioned below :
* colorPrimary
* colorPrimaryDark
* colorAccent
* sendBtnImgColor : For changing send button image color
* sendBtnBgColor : For changing send button background color
* loaderColor : Progress Bar color
* dateBgColor : Chat date background color
* dateTextColor : Chat date text color
* outgoingChatBgColor : Outgoing chats background color
* outgoingChatTxtColor : Outgoing chats text color
* outgoingChatTxtLinkColor : Outgoing chats link color (if present in chat)
* incomingChatBgColor : Incoming chats background color
* incomingChatTxtColor : Incoming chats text color
* incomingChatTxtLinkColor : Incoming chats link color (if present in chat)
* userTxtColor : user name color
* chatInputTxtColor : chat typed text color 
* chatInputTxtHintColor : chat input text hint color 

### After defining your custom theme pass the style into the ChatDetailActivity.

