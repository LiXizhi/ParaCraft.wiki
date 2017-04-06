## ParaCraft Change Log 2017
> Click [here](http://www.evernote.com/l/ALGymMtcwlJDT5c6frUlCQPzTAbHn8LqLwE/) for most recent daily log

2017.3.29-2017.4.6
- report and meeting at anhui
- keepwork website pre-alpha online 
- git data source implemented for keepwork
- fixed crash on some animated fbx model 
- buffer picking api fully exposed and implemented
- CAD algorithm further studied.
- fixed mine-type for svg and a few other files. 
- TableDB raft implementation stage 1

2017.3.22-2017.3.28
- fixed physics mesh index error and uses 32bits indices for paraxmodel.
- wikicraft project tech demo released with gitlab datasource and a number of wiki mods. 
- studied mesos+marathon+chronos for distributed operating system.
- studied docker containers in addition to vm
- New NPL Tools 30%
- Paracraft tutorial annotations for dozens of videos.
- fixed build-in tutorial task sorting by filename instead of date time. 
- fixed png image reader with single colors.
- BMaxToParaXExporter 80%

2016.3.20-2016.3.21
- fixed epsilon in moving entity
- fixed shift key when creating blocks.
- fixed NPL.load return value with npl extension 
- fbx diffuse color is exported. 

2016.3.17-2016.3.19
- fix luajit 5.2 compat in script
- Async resource queue can now automatically grow when full
- Set/GetFieldCData supported for accessing big C++ data structure via ffi. 
- ParaXModelAttr implemented for accessing parax file details via NPL

2016.3.15-2016.3.16
- paper world project reviews
- guid class added.
- std::thread crash with static boost in ubuntu and gcc 4.8.4

2017.3.8-2017.3.14
- NPL docs site implemented and published with attachable third-parties 
- merged NPL MAC build to master
- enable_file_monitor attribute for npl_script_handler in web framework. 
- reviewed third-party MVC web framework developed for NPL
- wikicraft renamed to keepwork.com, deployed and reviewed for dev. 
- NPL Cluster Site reviewed
- mem_cache in web framework now support expire time
- `./build_linux.sh 6` now supports parallel build to decrease build time on dev machine. 

2017.3.4-2017.3.7
- fixed mod open folder
- wikicraft editor refined
- NPLCAD 3,4 opened
- NPLCAD support include command
- fixed a crash when render queue overflow
- NPLRuntime appveyor now uses build-matrix
- RenderOrder attribute added and implemented to pipeline
- "zwrite" and "ztest" effect params added to ParaObject. 
- updated pipeline wiki doc

2017.3.3
- ParaIO.GetText automatically does utf16 conversion according to byte order. 
- NPL.load now hooks into require.

2017.3.2
- NPL vs plugin update 2.8 released with formatter
- NPLRuntime 32bits/64bits installer finished with appveyor auto deploy
- NPL.load now support file based module name and doc updated.
- new command: /pointtexture off

2017.2.28
- Fix NPL.load with relative path with coroutine threads.
- Starting Shenzhen ACM animation contest for youth.
- NPL.filename added. 
- NPL delayed export supported.
- require function now support NPL.load

2017.2.25-2017.2.27
- NPL.export implemented with test cases that support cyclic dependency. 
- filename attribute added for NPL runtime state.
- NPL runtime nsis installer finished. AppVeyor added for NPL Runtime. 
- published NPL CAD 3.6 tutorial. 
- NPL CAD stage 2 almost complete with performance optimization. 

2017.2.24
- NPL.load will return cached file module. 
- openstreet and bing map studied.
- file based module system designed on wiki.

2017.2.22-2017.2.23
- open image with 8 bits png indexed color supported. updated test file and wiki doc.
- XFile parser is supported on server version.

2017.2.18-2017.2.20
- fixed FBX with too many indices
- wikicraft project team building
- NPLRuntime appveyor ci added
- git sync auto pullback script

2017.2.10-2017.2.17
- rpc now support timeout in NPL DSL.
- fixed fbx with too many vertices
- NPLRuntime now supports dll build 
- NPLRuntime now support appveyor ci under windows.
- github ci backup done
- NPLCAD 2 bug fix
- wikicraft project refined and merged, fully support github data source. 
- lots of recruiting
- NPL project planned

2017.2.5-2017.2.9
- fixed comments in npl def statement.
- npl language service for vs 2017 published and uploaded
- NPLCAD stage 2 finished and published alpha version.
- rpc class added and added for NPL dsl, now support multiple thread and remote thread
- fixed block types id 81
- wikicraft group meeting and team rebuilding
- crc32 added to core npl package

2017.1.27-2017.2.3
- NPL meta compiler several bug fixes
- NPL language service fixed several bugs
- NPL dgit stage 2 finished.
- implemented and tested rsa lib in NPL
- started Chinese language project on coding

2017.1.26
- fixed nested NPL.load with *.npl files.

2017.1.21-2017.1.25

- FBX parser now support unlimited vertices provided they are in increasing order.
- fixed transparency of static fbx model
- NPL language service now support formatter and new meta-programming syntax
- release NPLCAD 3.5 tutorial video
- npl compiler now support meta compiler as well
- *.npl file can be used as startup file.

2017.1.1-2017.1.20
- NPL meta compiler integrated
- rsa and bigint added to NPL
- worldshare mod added
- fixed physics engine in block world
- NPL cad extended with meta programming
- STL exporter refined.
- fixed NPL c++ plugin samples and build file and documentation
- a trip to Beijing about education in applied math
- chrome embeded framework is refined.
- released NPL CAD 3.3 and 3.4 tutorial video

Older Change logs:
  * [日志2016](ParaCraft-Change-Log-2016)
  * [日志2015](ParaCraft-Change-Log-2015)
  * [日志2014](ParaCraft-Change-Log-2014)
  * [日志2012-2013](ParaCraft-Change-Log-2012-2013)