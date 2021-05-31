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





