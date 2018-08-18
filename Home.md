# Didong Overview
Didong is an android application which uses [android calendar](https://developer.android.com/guide/topics/providers/calendar-provider) to store [activity follow-up](https://github.com/ptitcoutu/didong/wiki/Activity-follow-up) and retrieve activity reporting.

## Technical Stack
### App development
Didong is written in [kotlin](https://kotlinlang.org/) to allow high level development in android. 
Didong uses dependency injection by using [Kodein-DI](https://github.com/Kodein-Framework/Kodein-DI) which seems to be more adapted to android kotlin development thant Dagger (it seems Koin could be another good alternative but it didn't exist at the start of the project).

### Test development
The tests are written in jUnit and [Spek](https://spekframework.org/). In order to develop unit test the mock and stub are created using [MockK](https://mockk.io/) and assertions are enhanced by using [Expekt](https://github.com/winterbe/expekt) and [Kluent](https://github.com/MarkusAmshove/Kluent)
