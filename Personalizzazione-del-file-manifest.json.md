Vediamo ora come personalizzare il nostro file manifest.json sostituendo i vari ###:

short_name: il nome breve della mia applicazione (per esempio "pixed")
name: il nome completo dell'applicazione (per esempio "pixed web app")
description: la descrizione della mia applicazione
icons: le icone che verranno visualizzate sul telefono; in genere bastano due png, formato 192x192 e 512x512 (per coprire la maggiorparte dei device)
start_url: la prima pagina, in genere è "/", ossia la root (la homepage)
background_color: colore personalizzato per l'app (nel mio caso l'arancione pixed)
display: la visualizzazione dell'app. Può essere scelto tra standalone, fullscreen o minimal-ui
scope: anche qui possiamo lasciare "/"
theme_color: colore personalizzato per l'app (nel mio caso l'arancione pixed)
shortcuts: parte più interessante, possiamo creare delle scorciatoie che vanno direttamente a delle pagine specifiche del sito. Nel mio caso ho inserito due scorciatoie al blog e e ai contatti. Per ogni scorciatoia è necessario definire:
nome
short_name
usl
icona
