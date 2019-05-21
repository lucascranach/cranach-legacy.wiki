## 01: 010-iipimage.sh
Erzeugt pyramidale TIFFS. Bilder müssen in CURRENT_IMPORT liegen.

## 02: 020-moveImages.sh
Kopiert die Bilder ins IIPIMAGES Verzeichnis. Bilder müssen in CURRENT_IMPORT liegen.

## 03: 030-thumbnails.sh
Erzeugt Thumbs und schiebt sie ins http Verzeichnis.

## 04: 040-cn-symlinks.sh
Referenziert die Bilder ins HTML Verzeichnis.

## 05: 050-searchDocs.sh
Verschiebt die PDFs an den richtigen Ort. Daten müssen in CURRENT_IMPORT liegen.


## Sonderfälle
RKD Museum 

## Serviceskripte

### deleteOrigin.sh
Löscht die Originale vom Server. Aus den Originalen wird ein pyramidale TIFFS für die Anzeige. Vor dem nächsten Update können daher die Originale gelöscht werden.