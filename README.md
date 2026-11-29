# The Windows Services Manager Utility

The **WindowsServiceUtil** program assists you in setting up any application to run as a Windows Service.

Internally, the program utilizes the **NSSM** command line utility to create and manage Windows Services. Unlike Microsoft's own tool, **srvany**, and other service helpers, NSSM effectively handles failures when running a service. It actively monitors the service and will restart it if it crashes, which is crucial for maintaining service availability.

Additionally, NSSM logs its progress in the Windows Event Log, allowing you to diagnose any issues that may arise with the application.

The workspace also includes a template, **DFServiceProgram1**, to help you build your own DataFlex program that can function as a Windows Service. This is beneficial for both Windows Desktop applications and WebApp applications.

![This is how the WindowsServices.src program looks:](Bitmaps/WindowsServices.png)

## Writing a service program: OnProcess and OnStop

A service program has one object of the class `cDFService` (`AppSrc\DFService.pkg`; see
`DFServiceProgram1.src`). Its `DoProcess` loop sends `OnProcess` every `piSleepBetweenProcess`
milliseconds until Windows asks the service to stop:

```
Object oMyService is a cDFService
    Set piSleepBetweenProcess to 10000      // OnProcess every 10 seconds

    Procedure OnProcess
        // the work - for a long job, check now and then:
        //     If (ServiceStopRequested(Self)) Procedure_Return
    End_Procedure

    Procedure OnStop
        // sent once when the service is stopped: close files, finish a log
    End_Procedure
End_Object
```

- **How a service stops.** NSSM stops a program by posting WM_CLOSE to its windows and WM_QUIT to its
  threads. The wait between two `OnProcess` calls wakes up for those messages, so the loop ends, `OnStop`
  runs, and the program ends by itself. The wait used to be a plain `Sleep` that never read the messages,
  so every stop ended in NSSM killing the program, in the middle of whatever it was doing.
- **`ServiceStopRequested`** reads the message queue without waiting, so a long `OnProcess` can return early.
- **Keep `OnStop` short.** The Services Manager installs a service with NSSM's stop settings
  `AppStopMethodSkip 1` (no Ctrl+C step: a DataFlex program has no console) and
  `AppStopMethodWindow 10000`: the program gets 10 seconds after the stop request before NSSM kills it.
  A service installed before this change keeps NSSM's defaults until it is removed and installed again.
- **The log** (`Programs\<program>_Logfile.txt`) ends with "Stop requested", "OnStop done - the service
  stopped cleanly" and "Exit_Application Service exited" after a clean stop.

## Setup after cloning

**DataFlex 26:** open **`WindowsServices.sws`** in the DataFlex 26 Studio. Its libraries (RDCToolsLib,
DFAbout, vWin32fh, and DFUnit for the unit tests) are DataFlex 26 packages: the Studio, or `df-cli config
WindowsServices.sws`, installs them into `DfPkg\` from `WindowsServices.sws.lock`. `DfPkg\` is not
committed. The programs are 32-bit, as before.

**DataFlex 25:** `WindowsServices25.0.sws` is still there. Its libraries are **not** stored in this
repository either (they are gitignored). Run **`setup.bat`** once from the repository root and it
provides them, behaving differently by machine so one arrangement serves both maintainer and user:

- On a machine with the shared RDC library pool next door (a sibling `..\Libraries` carrying the
  marker file `.rdc-library-pool`), it makes `Libraries\` a **junction** to that pool — one shared,
  editable copy of every library.
- Otherwise it **clones** the libraries into this workspace's own `Libraries\` folder:
  isolated, self-contained, and it never writes anywhere outside this workspace.

It also runs `skip-local-data.cmd` so your local `Data\` database changes stay on your machine and
are never tracked or pushed. Either way `Libraries\` is local-only and never committed — re-run
`setup.bat` any time it looks missing or out of date. (Because `Libraries\` may be a junction, do
not run `git clean -x` here.)

The database tables ship directly in `Data\`, so the workspace runs out of the box after setup (`WinServiceData.zip` is just a spare copy of the same baseline).

## Unit tests

`AppSrc\UnitTests.src` is the unit-test program of the workspace, built on
[DFUnit](https://github.com/NilsSve/Library-DFUnit) (a package in the DataFlex 26 workspace; for the 25.0
workspace `setup.bat` provides `Libraries\DFUnit`). The
tests are in `AppSrc\o<Subject>-Tests.pkg`, one file per subject, and `AppSrc\oUnit_Tests.pkg` lists them. The
first file covers the parts of `cWindowsServiceFunctions` that touch no Windows service: `ProperCase`, the
startup types `nssm.exe` reports put in words, and `ApplicationPath`. `oDFService-Tests.pkg` covers the wait
of a service program (`DFServiceWait.pkg`): WM_CLOSE and WM_QUIT end it at once, other messages do not.

Like the programs, the test program is 32-bit. It needs `Programs\nssm.exe` to compile, as
`WindowsServicesUtil.src` does. Compile `UnitTests.src` in the Studio and run it, or run
`Programs\UnitTests.exe -c` to get the results on the console (exit code 0 when all passed).
