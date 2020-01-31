## **Meso Android Architecture**

Updated 9.23.19

### **Programming Language**

The device and app modules are written in[ Kotlin](https://developer.android.com/kotlin), a language developed by JetBrains (the company behind Android Studio) that is fully interoperable with Java, but features more concise syntax, safer code, and other useful features.

### **Architecture**

#### **Clean architecture**

Our android apps are structured using the[ clean architecture design principles](http://five.agency/android-architecture-part-1-every-new-beginning-is-hard/) and is separated into three modules with cascading dependencies:

* domain is a pure Java library that represents the core business logic. It contains entities, repositories and use-cases - to understand what these are, please read through the design principles linked above.

* device is an Android library that contains components used by the Android application but are not tied to any specific UI implementations. These components can depend on the Android SDK and domain module and include implementation-specific code (e.g. implementing repositories). Components in this module could be shared amongst multiple Android applications.

* app is an Android application and contains all UI code as well as any classes that apply specifically to the enrollment application. Classes in the app module can depend on both device and domain classes.

Each module has its own build.gradle file with appropriate configurations. Dependencies are located in a centralized `dependencies.gradle` file which can be accessed by all modules.

#### **Few activities, many fragments**

In general we follow a pattern of having [few activities and many fragments per activity](https://www.toptal.com/android/android-fragment-navigation-pattern). A new activity should only be added if it encapsulates a piece of logic that handles a specific [intent](https://developer.android.com/guide/components/intents-filters) or uses different device permissions. Existing activities perform functions like taking photos, scanning QR codes, and handling authorization. All other standard UI pages in the app should be contained within the existing MainActivity (also called ClinicActivity in some flavors) and implemented as Fragments.

#### **Model-View-ViewModel (MVVM)**

As prescribed by the [MVVM](https://academy.realm.io/posts/eric-maxwell-mvc-mvp-and-mvvm-on-android/) paradigm, each Fragment has a corresponding ViewModel that contains the bulk of the business logic. Advantages of this are reducing fragment bloat, improving readability, and significantly increasing testability.

### **Libraries**

We use the following libraries as part of the application architecture that you should familiarize yourself with:

* Android[ ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel.html) and[ LiveData](https://developer.android.com/topic/libraries/architecture/livedata.html) for our[ MVVM](https://academy.realm.io/posts/eric-maxwell-mvc-mvp-and-mvvm-on-android/) UI Architecture

* Android[ Room](https://developer.android.com/topic/libraries/architecture/room.html) for persisting data on the device

* [Dagger](https://google.github.io/dagger/android.html) for[ dependency injection](https://android.jlelse.eu/fundamentals-of-dependency-injection-and-popular-libraries-in-android-c17cf48b5253)

* [RxJava](https://github.com/ReactiveX/RxJava) for[ reactive style programming](https://thoughtbot.com/blog/demystifying-reactive-android-apps)

* [Retrofit](http://square.github.io/retrofit/) for API calls

* [ThreetenABP](https://github.com/JakeWharton/ThreeTenABP) for date/time (see [below](https://docs.google.com/document/d/1g3mCaPNUED_RcOxNicKjY-arpmq5dMv-YR0F7SnW1D0/edit#heading=h.x0h7e8990c8y) for a detailed writeup of how we made this decision)

* Android[ JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler.html) for scheduling jobs (see below for a detailed writeup of how we made this decision)

### **Build Types**

[Build types and flavors](https://developer.android.com/studio/build/build-variants.html) are the Android way of defining different versions of an app.

We use **build types** to correspond to the type of environment the application is targeting such as development, staging or production. Different build types generally share most of the same code and functionality, with a few differences in configuration like API endpoints and app icons. By default Android provides debug and release build types, so we have co-opted them as our development and production environments respectively to avoid creating unnecessary build types. We have additionally created staging, sandbox, and demo build types for those respective environments.

### **Language Support**

Our android application supports multiple languages for strings. In order to toggle between languages, the user would click the top right menu and click "switch" language. 

There is one string file for every language:

* English: app/src/main/res/values/strings.xml

* Spanish: app/src/main/res/values-es/strings.xml

* French: app/src/main/res/values-fr/strings.xml

We do not have any translations for lists that are backed by a database record (i.e. billables, diagnoses, members)

For administrative divisions, as a workaround, we made this work by storing both the English and other language characters in the `name` field of the data model. 

**Testing**

We use [junit](https://junit.org/junit5/docs/current/user-guide/) for unit tests, [mockito](https://site.mockito.org/) for creating test mocks, and [robolectric](http://robolectric.org/) for integration tests. We also use [okReplay](https://github.com/airbnb/okreplay) to record/replay actual http requests/responses for features where we need to test real network requests. We do not have UI tests at the moment since we’ve found them to be brittle and difficult to maintain for apps with quickly changing UI and workflows. See [the 3 tiers of Android testing](https://medium.com/android-testing-daily/the-3-tiers-of-the-android-test-pyramid-c1211b359acd) to better understand the difference between unit, integration, and ui tests.

### **Suggested Reading**

**Clean Architecture**

* Introductory series:[ http://five.agency/android-architecture-part-1-every-new-beginning-is-hard/](http://five.agency/android-architecture-part-1-every-new-beginning-is-hard/)

* Tutorial:[ https://proandroiddev.com/creating-clean-architecture-multi-project-mvp-app-34d753a187ad](https://proandroiddev.com/creating-clean-architecture-multi-project-mvp-app-34d753a187ad)

**MVC vs MVP vs MVVM**

* Guide:[ https://academy.realm.io/posts/eric-maxwell-mvc-mvp-and-mvvm-on-android/](https://academy.realm.io/posts/eric-maxwell-mvc-mvp-and-mvvm-on-android/)

**Reactive Programming/RxJava**

* Introduction to Reactive Programming:[ https://gist.github.com/staltz/868e7e9bc2a7b8c1f754](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754)

* Introduction to RxJava:[ https://academy.realm.io/posts/gotocph-jake-wharton-exploring-rxjava2-android/](https://academy.realm.io/posts/gotocph-jake-wharton-exploring-rxjava2-android/)

* Guide to RxJava:[ https://blog.mindorks.com/rxjava-anatomy-what-is-rxjava-how-rxjava-is-designed-and-how-rxjava-works-d357b3aca586](https://blog.mindorks.com/rxjava-anatomy-what-is-rxjava-how-rxjava-is-designed-and-how-rxjava-works-d357b3aca586)

**Dagger/DI**

* Introduction:[ https://medium.com/@isoron/a-friendly-introduction-to-dagger-2-part-1-dbdf2f3fb17b](https://medium.com/@isoron/a-friendly-introduction-to-dagger-2-part-1-dbdf2f3fb17b)

**Room**

* Introductory series:[ https://android.jlelse.eu/android-architecture-components-room-introduction-4774dd72a1ae](https://android.jlelse.eu/android-architecture-components-room-introduction-4774dd72a1ae)

### **Using ThreeTen as DateTime library**

**Decisions**

* timestamps will be represented with the Instant class, which is the Java 8 equivalent (but more sensible version) of the Java 7 Date class. An Instant is the unix timestamp (time that has passed since epoch), which is ideal for all business logic. Like Date, it is stored in the DB as a Long.

* birthdate will be represented using the LocalDate class, which is a date class that has no time or timezone information. This maps best to how we're storing birthdates in the backend server (also as a Date). It also allows us to calculate age in a simple, straightforward way that does not depend on timezones. This is stored in the DB as an ISO-formatted string.

**Summary of options for Date/Time libraries**

1. Use the built-in **Java 7 Date and Calendar** libraries. Issue: these libraries are widely regarded to be poorly designed, largely deprecated, and likely to cause bugs. (Sources[ 1](https://codeblog.jonskeet.uk/2017/04/23/all-about-java-util-date/),[ 2](https://stackoverflow.com/a/1969651/3682584),[ 3](https://stackoverflow.com/a/1969528/3682584))

2. Use the new **Java 8 Time** library, which implements the new standard called JSR-310 and solves a lot of these problems. Issue: Android 7.0 (API 24+) supports some Java 8 features, but not the new Time library. Android 8.0 (API 26+ aka Oreo, the latest one released 6 months ago), does[ support the Time library](https://developer.android.com/about/versions/oreo/android-8.0.html#rt), but we are currently targeting 24, and our Moto G4s have unclear plans of upgrading to Android 8.0.

3. Use **Joda-Time** (a completely separate, independently-developed date/time library that’s been popular among the Java community for years and is what helped create the JSR-310 standard). Issue: It is now going into maintenance mode, the creator has said that[ no new enhancements are planned](https://stackoverflow.com/a/29768532/3682584). Also, it’s an[ unnecessarily large library](https://github.com/JakeWharton/ThreeTenABP#why-not-use-joda-time) with[ 4700+ methods](https://peirr.com/jodatime-vs-threetenabp-android-datetime-tool-comparison/).

4. Use the *backport* of the new Java 8 Time library that works for Java 6 and 7 (aka "**ThreeTenBP**" meaning “JSR-310 Backport”). (Minor) Issue: This works for our pure Java module, but in an Android app module, it[ loads timezone info in an inefficient way](https://github.com/JakeWharton/ThreeTenABP#why-not-use-threetenbp).

5. Use **ThreeTenABP** by Jake Wharton. It is an adaptation of ThreeTenBP that loads timezone info more efficiently in Android, and is also much smaller than Joda-Time (with only[ 2800 methods](https://peirr.com/jodatime-vs-threetenabp-android-datetime-tool-comparison/)). This only works for Android app modules.

**Decision**: Use **ThreeTenBP** (option 4) for our pure java `domain` module and Android library `device` modules. Use **ThreeTenABP** (option 5) for our Android app `app` module.

One more thing: **ThreeTenABP** doesn’t work for unit tests in Android modules, since the library tries to use the Android resource system to load time-zone data files, but tests are run on the JVM and not a device. So, we have to use the original ThreeTen library for all our testCompiles in our Android modules as well. (Sources[ 1](https://github.com/JakeWharton/ThreeTenABP/issues/14),[ 2](http://binarycreations.blogspot.com/2016/02/using-three-ten-abp-in-jvm-unit-tests.html))

### **Android Background Schedulers**

We use the Android[ JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler) (API level 21+) to schedule background jobs. For example, every 15 minutes, there are services that run that push data to the server (SyncService) and fetch data from the server (FetchService).

Features:

* Intelligently runs depending on battery/charging state, idleness, and network connectivity

* All the dependencies before a job runs are configurable:

    * Whether a connection is required: [https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setRequiredNetworkType(int)](https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setRequiredNetworkType(int))

    * Backoff strategy if a job fails often: [https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setBackoffCriteria(long,%20int)](https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setBackoffCriteria(long,%20int))

    * How often to run: [https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setPeriodic(long)](https://developer.android.com/reference/android/app/job/JobInfo.Builder.html#setPeriodic(long)) 

### **Links to other background schedulers we considered:**

I would read in this order:

* [https://www.bignerdranch.com/blog/choosing-the-right-background-scheduler-in-android/](https://www.bignerdranch.com/blog/choosing-the-right-background-scheduler-in-android/) (excellent high-level overview of all the options out there as of 2016, ~10 min read)

* [https://speakerdeck.com/vrallev/doo-z-z-z-z-z-e](https://speakerdeck.com/vrallev/doo-z-z-z-z-z-e) - (slide deck by Evernote that gives overview of all options out there as of late 2017, includes code snippets and other helpful debugging tips at the end, ~10 min look-through)

* [https://developer.android.com/topic/performance/scheduling.html](https://developer.android.com/topic/performance/scheduling.html) (official Android discussion and recommendations of different background schedulers. suggests JobScheduler over AlarmManager and SyncAdapter unless necessary, ~5 min read)

* [https://blog.klinkerapps.com/android-o-background-services/](https://blog.klinkerapps.com/android-o-background-services/) (short read on future of background services with the latest Android 8.0 Oreo/API level 26+)

