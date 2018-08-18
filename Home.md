# Didong Overview
Didong is an android application which uses [android calendar](https://developer.android.com/guide/topics/providers/calendar-provider) to store [activity follow-up](https://github.com/ptitcoutu/didong/wiki/Activity-follow-up) and retrieve activity reporting.

## Technical Stack
### App development
Didong is written in [kotlin](https://kotlinlang.org/) to allow high level development in android. 

### Test development
The tests are written in jUnit and [Spek](https://spekframework.org/). In order to develop unit test the mock and stub are created using [MockK](https://mockk.io/) and assertions are enhanced by using [Expekt](https://github.com/winterbe/expekt) and [Kluent](https://github.com/MarkusAmshove/Kluent)
