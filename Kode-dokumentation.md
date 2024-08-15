### loadEvent (listner)
     Når siden er loaded, kald hentData

### hentData
    hent app data i lokal lager
    kald dataRecived med data 

### dataRecived kræver data 
    check dataformat
    hvis ok:
    sorter data
    ellers:
    send besked til errorHandling "bad dataformat"
    
