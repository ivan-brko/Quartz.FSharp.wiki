# About Quartz.FSharp

_Quartz.FSharp_ is an F# wrapper around Quartz.net with basic purpose of using _Quartz.net_ with more idiomatic F# code.

# Thick wrapper

_Quartz.FSharp_ is not supposed to be just a thin API wrapper around C# API of _Quartz.net_, but it is supposed to export different _Quartz.net_ applications as simple functionalities. This should make using the API more simple and require understanding less of Quartz.net internals, although all other configurability of _Quartz.net_ can be used if needed. 
Only one such pattern is implemented at the moment, and that is an `UnrecoverableJob`.

## UnrecoverableJob

`UnrecoverableJob` is a task that the application using the _Quartz.FSharp_ library uses to set a job for execution with execution time defined by a cron string. This job is unrecoverable because it stores all of its information only in RAM, so if the application restarts everything needs to be reinitialized, there is no option of storing serialized data in database and thus sharing it... Demo of the `UnrecoverableJob` can be seen in `Quartz.FSharp.Unrecoverable.Demo` project.