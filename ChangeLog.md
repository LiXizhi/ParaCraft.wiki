## ParaCraft Change Log 2018
> Click [here](http://www.evernote.com/l/ALGymMtcwlJDT5c6frUlCQPzTAbHn8LqLwE/) for most recent daily log

- pattern matching algorithm design and implementation [40%]
- [30%] css3 in mcml v2 

2018.2.15-2018.2.17
- fix animation help page
- tech roadmap written, NPL CAD roadmap clearified 

2018.2.8-2018.2.14
- added lib iconvert for encoding convert
- non-animated parax model will use static vertex buffer for the first 256MB. 
- luajit external frame unwinding is disabled under x64.
- studied frame unwinding 

2018.2.5-2018.2.7
- copy and paste any key frame data between movie blocks
- adi mod refactored to use component 
- parent bone link now support rotation with dedicated UI for parent link. 
- Fix parent bone link algorithm with local translation and rotation.
- fixed quaternion to euler angle conversion with any order. 

2018.2.3-2018.2.4
- bmax model can have unlimited blocks now instead of just 256 width. 
- newly exported ParaXModel has version 1.0.0.1, which support bigger index range. 
- fix parax exporter face visibility for adjacent blocks, parax exporter also support unlimited blocks. optimized performance.
- fixed vertex start attribute for bmax object in both c++ and parax exporter plugin. 
- studied wix builder and preview logics 
- fixed movie exporter crash bug since last release.

2018.2.1-2018.2.2
- fix NPL binary protocol conflict with custom NPL protocol
- fix bmax coplanar face wrapping
- delivery and marketing goals of 2018. Lots of meetings with headquarters
- proposal of ADI white paper for art guideline

2018.1.28-2018.1.30
- knowledge tracing blockchain designed
- fixed parax exporter without bones
- fixed win32 open folder with relative path. 
- web agent demo implemented with botui. 

2018.1.26-2018.1.27
- fixed parax exporter with non-decimal movie length
- designed chat bot data interface for agent interface
- NPL lab contract initial draft and review 
- smart contract studied in details. 

2018.1.24-2018.1.25
- fixed black color block not exported to paraxmodel
- haqi server changes to new buildings. fixed haqi2 proxy.
- custom TCP message supported in NPLRuntime

2018.1.21-2018.1.23
- studied blockchain and its applications in education and knowledge system.
- script API support get current executable real path

2018.1.19-2018.1.20
- replaced old base64 implementation
- fix child movie block and blocks not selectable in movie mode.
- movie mode can now edit blocks when no actor is selected. 

2018.1.17-2018.1.18
- fixed npl file server cache with different http encoding
- discussed web agent framework and its application in education
- keepwork servers moved to a new place, fix paracraft CI with new ips
- merged double click and triple click multiline edit box

2018.1.13-2018.1.16
- fixed last camera key frame not played if it is very close to the previous key frame
- strategy doc written and reviewed
- nplc is already added to win32/64 installer and fixed win32 installer failing to load dll bug. 

2018.1.11-2018.1.12
- ParaIO.readline supported with tty and readline library under linux. 
- fix executable path not follow link under MAC
- nplc fully implemented on linux, mac and windows
- mcml2 support http texture and text shadow

2018.1.9-2018.1.10
- fixed web socket in NPL connection to support long data grams.
- nplc interpreter mode is added by default in linux.
- optimized lua build and link options. 
- ParaX exporter now support saving bone names and unnamed bones are named same as bmax model file. 

2018.1.8
- fix camera entity manipulator when there is no position key. 
- Fix mcml 1.0 StyleItem conflict with 2.0
- added effect file call back 
- bipedobject now support geoset, merged avatar css pr. 

2018.1.5-2018.1.7
- parax file can now preserve bone names
- fix fbx to x exporter, where offset matrix are supported
- all transformation nodes without animation are collapsed into a single node to save CPU computation at load time. 
- various fixes for absolute world path and writable path 
- fixed block region lock api during load time. 
- movie block to parax exporter will ignore non-solid block and also support non-color blocks

2018.1.4
- generate warning for corrupted region file. 
- sandbox mode attribute added, which will check whether file write is allowed outside application directory. 

2018.1.3
- worldshare plugin now support custom world writable file path folder. 
- fix open file dialog with non-absolute path
- fix exporter with absolute path or path with space in path. 
- FBX now support relative path texture, or texture relative to app root. Updated doc. 
- fixed several bugs when switching to absolute world directory in paracraft. 

2018.1.2
- NPL web socket support any text or binary format and wiki doc refined
- multiline edit box now supports line number and fixed some drawing glitches
- web agent framework discussed.

2018.1.1
- writable path is honored when creating or loading new world. By default it is the working directory.
- fixed invalid texture file reload
- Video tutorial: Paracraft block model and parax exporter
- checkpoint block design and implementation. 

