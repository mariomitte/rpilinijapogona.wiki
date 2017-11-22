# Korištenje aplikacije
* Gumb `PLAY` služi za pokretanje video streama,
* Gumb `STOP` zaustavlja video stream,
* Za kreiranje fotografije dovoljno je pritisnuti gumb `KAMERA`,

# Live video reprodukcija | _raw format h264_
* Za reprodukciju VIDEO streama preporučuje se koristiti "VLC media player".
* Iz VLC menija i otvaranje "File/Mrežne veze" gdje se unosi "Mrežni URL"
* koristi se slijedeći format za "Mrežni URL" `tcp/h264://moja_RPi_adresa:8001/`

# Pohrana fotografija
* Fotografije su pohranjene u folderu /home/pi/media/
_Ukoliko ne postoji folder `media`, potrebno ga je kreirati_

_dokumentacija za rad sa RPi kamerom "http://picamera.readthedocs.io/en/release-1.10/recipes1.html#recording-to-a-network-stream"_