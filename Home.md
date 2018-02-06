Welcome to the Android_Guide wiki!

Live Data 
=========
<pre>
allprojects {
    repositories {
        jcenter()
        maven { url 'https://maven.google.com' }
    }
}
</pre>
build.gradle
<pre>
compile 'android.arch.lifecycle:runtime:1.0.0-alpha3'
compile 'android.arch.lifecycle:extensions:1.0.0-alpha3'
</pre>
Initialize Observable Variable
```java
   private MutableLiveData<String> newMsg = new MutableLiveData<>();
   newMsg.postValue("Disconnected"); // Update From Outside UI Thread
   newMsg.setValue("No"); // Update from inside thread
```
Make Observer from another class
```java
      final SocketConnection instance = SocketConnection.getInstance();
        instance.getMessage().observe(this,
                msg -> socketTv.setText(msg));
```
Links
-----
* http://www.zoftino.com/android-livedata-examples
* https://developer.android.com/reference/android/arch/lifecycle/LiveData.html
