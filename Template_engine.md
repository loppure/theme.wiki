# Template engine

Nello sviluppo di Theine 2 (in minor modo anche in Theine 1) ho cercato di
tenere il più possibile separate le singole parti (*unità*) che compongono il
framework. Questa tecnica, nota anche come *separation of concerns* (non ho
idea di come si possa tradurre in italiano) permette di scrivere codice più
modulare, quindi anche più scalabile.

L'idea di tenere separata la *business logic* dalla visualizzazione dei dati
è alla base della maggior parte dei framework MV*.

Theine cerca di essere un framework *MVC* (Model-View-Controller) sebbene il
componente *Model* sia assente. È WordPress che, bene o male, gestisce
l'aspetto *Model*. Questo rende Theine un framework *VC* ma non suona bene
quanto *MVC*.

I template engine permettono di *astrarre* sull'*impaginazione* dei dati.
Infatti, i medesimi dati, possono essere usati per renderizzare una pagina web
oppure un file json, o xml, o qualunque altro formato.
