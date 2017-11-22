# Preuzimanje Raspbian OS-a - [LITE](https://www.raspberrypi.org/downloads/raspbian/)
    * Instalacija na sdcard, min 8GB `unzip -p 2017-04-10-raspbian-jessie-lite.zip | sudo dd of=/dev/sdX bs=4096 status=progress`
    * Nakon instalacije u sdcard/boot/ direktorij kreirati .txt datoteku naziva ssh i pohraniti praznu, nakon čega će biti moguće umetnuti sdcard u RPi3 i pokrenuti OS.
    * Headless povezivanje naredbom `ssh pi@remote_host`

