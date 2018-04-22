
download an install god from:
[https://github.com/fiorix/go-daemon](https://github.com/fiorix/go-daemon)

create a shell script gouniversal.sh

    #!/bin/sh
    
    cd /yourdir/
    god ./amd64

and run it with cron at system startup

    @reboot sh /yourdir/gouniversal.sh
