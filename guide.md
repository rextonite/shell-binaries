repository/<br>
├── bin/<br>
│   ├── sh<br>
│   ├── toybox<br>
│   └── toolbox<br>
├── apex/<br>
│   └── com.android.runtime/<br>
│       ├── bin/<br>
│       │   └── linker64<br>
│       └── lib64/<br>
│           └── bionic/<br>
│               ├── libc.so<br>
│               |── libdl.so<br>
|               └── libm.so<br>
└── system/<br>
    └── lib64/<br>
        |── ld-android.so<br>
        |── libcrypto.so<br>
        |── libz.so<br>
        |── liblog.so<br>
        |── libprocessgroup.so<br>
        |── libselinux.so<br>
        |── libbase.so<br>
        └── libc++.so<br>


already in:
- sh
- toybox
- toolbox
- linker64
- libc.so
- libdl.so
- ld-android.so
  
- libcrypto.so
- libz.so
- liblog.so
- libprocessgroup.so
- libselinux.so
- libm.so
- libbase.so
- libc++.so

needed:
- none

repository:
guide.md
bin/{all binaries}