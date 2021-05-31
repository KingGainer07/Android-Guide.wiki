# Activity Lifecycle In Android:

## Table Of Content
1. Activity Lifecycle In Android:
2. Activity Lifecycle Example In Android Studio:
3. Output:

Activity Lifecycle In Android:

As mentioned earlier, activities are the foundations upon which you build screens for your app. They encompass multiple components the user can interact with, and it’s likely that your app will have multiple activities to handle the various screens you create.

Having all these activities doing different things makes it sound like developing an Android app is a complicated undertaking.

Fortunately, Android handles this with specific callback methods that initiate code only when it’s needed. This system is known as the activity lifecycle.

Handling the various lifecycle stages of your activities is crucial to creating a robust and reliable app. The lifecycle of an activity is best illustrated as a step pyramid of different stages linked by the core callback methods:

![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/activity_lifecycle_pyramid.png)

***
Following the diagram above, you can picture the lifecycle in action as it courses through your code. Take a closer look at each of the callbacks:

* onCreate(): Called by the OS when the activity is first created. This is where you initialize any UI elements or data objects. You also have the savedInstanceState of the activity that contains its previously saved state, and you can use it to recreate that state.

* onStart(): Just before presenting the user with an activity, this method is called. It’s always followed by onResume(). In here, you generally should start UI animations, audio based content or anything else that requires the activity’s contents to be on screen.

* onResume(): As an activity enters the foreground, this method is called. Here you have a good place to restart animations, update UI elements, restart camera previews, resume audio/video playback or initialize any components that you release during onPause().

* onPause(): This method is called before sliding into the background. Here you should stop any visuals or audio associated with the activity such as UI animations, music playback or the camera. This method is followed by onResume() if the activity returns to the foreground or by onStop() if it becomes hidden.

* onStop(): This method is called right after onPause(), when the activity is no longer visible to the user, and it’s a good place to save data that you want to commit to the disk. It’s followed by either onRestart(), if this activity is coming back to the foreground, or onDestroy() if it’s being released from memory.

* onRestart(): Called after stopping an activity, but just before starting it again. It’s always followed by onStart().

* onDestroy(): This is the final callback you’ll receive from the OS before the activity is destroyed. You can trigger an activity’s desctruction by calling finish(), or it can be triggered by the system when the system needs to recoup memory. If your activity includes any background threads or other long-running resources, destruction could lead to a memory leak if they’re not released, so you need to remember to stop these processes here as well.

# Fragment Example In Android Studio:



***
Step 1: Create a new project and name it AndroidFragmentDemo

![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android03.png)

***
Step 2: Open res -> layout ->activity_main.xml (or) main.xml and add following code:

In this step we open xml file and then create a fragment to display the Fragment in our Activity.

***
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android04.png)

***
Step 3: Now we need a Fragment and a xml layout(xml) file. So create a new Fragment by right click on your package folder and create class and name it FragmentOne,FragmentTwo and add the following code in it.

![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android07.png)
***
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android07_1.png)

***

![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android08.png)
***
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android08_1.png)

***
Step 4: Open   src -> package -> MainActivity.java.
***
The following code in it.
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android09.png)


***
Step 5: Run and Output
The following code in it.
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android10.png)

***
![](https://github.com/KingGainer07/Android-Guide/blob/main/Picture/Android11.png)





