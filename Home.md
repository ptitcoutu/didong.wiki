# Didong Overview
Didong is an android application which uses [android calendar](https://developer.android.com/guide/topics/providers/calendar-provider) to store [activity follow-up](https://github.com/ptitcoutu/didong/wiki/Activity-follow-up) and retrieve activity reporting.

## Technical Stack
### App development
Didong is written in [kotlin](https://kotlinlang.org/) to allow high level development in android. 
Didong uses dependency injection by using [Kodein-DI](https://github.com/Kodein-Framework/Kodein-DI) which seems to be more adapted to android kotlin development than Dagger (it seems Koin could be another good alternative but it didn't exist at the start of the project).

NB : we could use [koin](https://insert-koin.io/) as dependency injection framework but there's no for the moment any integration for [Spek](https://spekframework.org/). It will come soon because of a [PR](https://github.com/InsertKoinIO/koin/pull/107) in the [koin](https://insert-koin.io/) in the project about it.

NB of NB : the change to koin could simplify the integration of [MvRx](https://github.com/airbnb/MvRx) framework which could be useful to simplify the development of the view and asynchronous processing and reactive programming to simplify the way the model and the views are synchronized.

### Test development
The tests are written in jUnit and [Spek](https://spekframework.org/). In order to develop unit test the mock and stub are created using [MockK](https://mockk.io/) and assertions are enhanced by using [Expekt](https://github.com/winterbe/expekt) and [Kluent](https://github.com/MarkusAmshove/Kluent)
