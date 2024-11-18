https://fabloch.github.io/sandbox/documentation.html
https://www.youtube.com/watch?v=NXD7Dfo7Ngo 

https://ica-proc.copernicus.org/articles/5/1/2023/ica-proc-5-1-2023.pdf

Χρήση πολλαπλών οθονών 
Εάν εκτελείτε ένα Sandbox AR από φορητό υπολογιστή ή εάν ο επιτραπέζιος υπολογιστής σας διαθέτει μια κύρια οθόνη εκτός από τον προβολέα sandbox, μπορείτε να πείτε στο **CalibrateProjector** και στο SARndbox να χρησιμοποιήσουν τον προβολέα και να αφήσετε την κύρια οθόνη για άλλους σκοπούς, όπως η έναρξη σεναρίων ή η **εμφάνιση δευτερεύουσας προβολής** του εικονικού τοπογραφικού χάρτη από αυθαίρετες απόψεις. Αρχικά, καθορίστε σε ποια θύρα εξόδου βίντεο είναι συνδεδεμένος ο προβολέας sandbox.

`$xrandr | grep connected`

 Στη συνέχεια, κατευθύνετε το CalibrateProjector και το SARndbox να ανοίξουν τα παράθυρά τους στη θύρα εξόδου βίντεο, επεξεργάζοντας τα αντίστοιχα αρχεία διαμόρφωσής τους:

`vi ~/.config/Vrui-4.6/Applications/CalibrateProjector.cfg` 
`vi ~/.config/Vrui-4.6/Applications/SARndbox.cfg` 

Και στα δύο αρχεία, εισαγάγετε την ακόλουθη ρύθμιση **outputName** στην υπάρχουσα ενότητα **Window**: 
        `section Window`
            `...`
            `# Open the window on a specific video output port:`
            `outputName <port name>`
            `...`
        `endsection`

Το βοηθητικό πρόγραμμα xrandr μπορεί επίσης να χρησιμοποιηθεί για την ενεργοποίηση ή απενεργοποίηση συνδεδεμένων οθονών/προβολέων
Ενεργοποίηση προβολέα:

`xrandr --output DVI-I-1 --auto --primary --output HDMI-0 --auto --right-of DVI-I-1`

Aπενεργοποιήση προβολέα:
`xrandr --output DVI-I-1 --auto --primary --output HDMI-0 --off`

Βήμα 19: Εμφάνιση δευτερεύουσας προβολής του AR Sandbox Εάν έχετε πολλές οθόνες συνδεδεμένες στον υπολογιστή που εκτελεί το AR Sandbox και έχετε κάνει τη ρύθμιση πολλαπλών οθονών στο [Βήμα 18](http://idav.ucdavis.edu/%7Eokreylos/ResDev/SARndbox/SoftwareInstallation.html#Step18), τότε μπορείτε να εμφανίσετε ένα δεύτερο παράθυρο οθόνης που δεν αναπαράγει απλώς η προβολή που εμφανίζεται στο ίδιο το sandbox, αλλά μπορεί να εμφανίσει την καταγεγραμμένη τρισδιάστατη τοπογραφία από αυθαίρετες οπτικές γωνίες, σε πλήρη τρισδιάστατη εικόνα, όπως εξηγείται σε [αυτό το βίντεο](https://www.youtube.com/watch?v=NXD7Dfo7Ngo)

Ανεξάρτητη προβολή στη δευτερεύουσα οθόνη.

`vi ~/src/SARndbox-2.6/RunSARndbox.sh`

Από προεπιλογή, το SARndbox εφαρμόζει επιλογές εμφάνισης από τη γραμμή εντολών σε όλα τα παράθυρα που ανοίγει, αλλά αυτό μπορεί να παρακαμφθεί χρησιμοποιώντας την επιλογή **-wi**, όπου είναι ο μηδενικός δείκτης ενός παραθύρου. Αφού δει αυτό το όρισμα, το SARndbox θα εφαρμόσει όλες τις ακόλουθες επιλογές εμφάνισης σε όλα τα παράθυρα με το ίδιο ή μεγαλύτερο ευρετήριο και θα επαναφέρει επίσης την επιλογή -fpv. Επομένως, προσθέστε τα ακόλουθα στη γραμμή εντολών του SARndbox:

`./bin/SARndbox -uhm -fpv **-wi 1** -rws`

Το όρισμα (προαιρετικό) -rws θα σχεδιάσει το νερό ως τρισδιάστατη επιφάνεια αντί να το εφαρμόσει στην τοπογραφία ως υφή, όπως είναι η προεπιλεγμένη ρύθμιση. Αυτό θα δημιουργήσει μια καλύτερη αναπαράσταση της ροής του νερού όταν φαίνεται από λοξές γωνίες. Μετά από αυτές τις αλλαγές, το AR Sandbox θα εμφανίσει μια πλοηγήσιμη τρισδιάστατη προβολή του τρισδιάστατου μοντέλου τοπογραφίας, συμπεριλαμβανομένου του νερού που αντλείται ως πραγματική επιφάνεια 3D, στη δευτερεύουσα οθόνη. Η δευτερεύουσα οθόνη μπορεί να περιστραφεί, να μεταφραστεί και να κλιμακωθεί

Εμφανίση μιας διαφορετικής προβολής κατά την εκκίνηση.
Δεξί κουμπί του ποντικιού για να εμφανιστεί το κύριο μενού της εφαρμογής. 
Μετακινήστε το ποντίκι στην τελευταία καταχώρηση, «Vrui System», και από εκεί στο υπομενού «Προβολή», μετά στην καταχώρηση «Αποθήκευση προβολής…» και αφήστε εκεί το δεξί κουμπί του ποντικιού. Αυτό θα ανοίξει ένα παράθυρο διαλόγου επιλογής αρχείου όπου μπορείτε να καθορίσετε ένα όνομα αρχείου και θέση για το αρχείο προβολής που πρόκειται να γραφτεί. Αφήστε το προεπιλεγμένο όνομα αρχείου ("SavedViewpoint0001.view") και την προεπιλεγμένη θέση (ο κατάλογος έργου του AR Sandbox) και πατήστε το κουμπί "OK". Αυτό θα κλείσει το παράθυρο διαλόγου επιλογής αρχείου και θα αποθηκεύσει την τρέχουσα προβολή στο επιλεγμένο αρχείο. 

`vi ~/src/SARndbox-2.6/RunSARndbox.sh` 
`./bin/SARndbox -uhm -fpv -wi 1 -rws **-loadView SavedViewpoint0001.view**` 

***
Χρήσιμο:
`http://doc-ok.org/?p=2638#more-2638` 
`https://github-wiki-see.page/m/maphew/SARndbox/wiki/SARndbox-Command-Line-Options`

Digital elevation models (DEM)
https://ica-proc.copernicus.org/articles/5/1/2023/ica-proc-5-1-2023.pdf

***
Οδηγίες για αλλαγή του color map file
Create an alternate color map file. Find “HeightColorMap.cpt” and copy it, in the same folder, to “HeightColorMap-lava.cpt”. 

The four columns in cpt files are (left to right): elevation, red, green, and blue. 

Edit “HeightColorMap-lava.cpt” to swap the red and blue values for all elevations below sea level. 
For example, the first line (“-40.0 0 0 80”) becomes “-40.0 80 0 0”.

$echo "**colorMap** HeightColorMap-lava.cpt" > SARndbox.fifo 
to change to the lava color map. 

$echo "**colorMap** HeightColorMap.cpt" > SARndbox.fifo 
to change to the default color map.

$echo "colorMap <color map file>" > SARndbox.fifo 
to the “switch” scripts to match the color map to the texture.

HeightColorMap-lava.cpt

HeightColorMap.cpt
`-40.0    0   0  80`
`-30.0    0  30 100`
`-20.0    0  50 102`
`-12.5   19 108 160`
 `-0.75  24 140 205`
 `-0.25 135 206 250`
 `-0.05 176 226 255`
  `0.0    0  97  71`
  `0.25  16 122  47`
  `2.5  232 215 125`
  `6.0  161  67   0`
  `9.0  130  30  30`
 `14.0  161 161 161`
 `20.0  206 206 206`
 `25.0  255 255 255`

https://www.pygmt.org/dev/tutorials/advanced/3d_perspective_image.html#sphx-glr-tutorials-advanced-3d-perspective-image-py
