Η τεχνολογική εξέλιξη στο τομέα της ηλεκτρονικής έχει φέρει επανάσταση τα τελευταία δέκα χρόνια στη παραγωγή πλακετών όπου φέρουν προγραμματιζόμενους μικροεπεξεργαστές παρέχοντας ένα μεγάλο φάσμα εφαρμογών. Μερικές γνωστές κοινότητες σχεδιασμού ηλεκτρονικών ανοικτού κώδικα είναι οι Raspberry , Pcduino , Beaglebone και τέλος η κοινότητα Arduino. Κάθε μια μπορούμε να πούμε ότι έχει εξειδίκευση σε διαφορετικό τεχνολογικό τομέα από τη στιγμή όπου κάθε πλακέτα περιέχει διαφορετικό αριθμό εισόδων – εξόδων αλλά και διαφορετικού είδους . 

Στο συγκεκριμένο project  επιλέχτηκε σαν πλακέτα επίδειξης μικρής κλίμακας η Arduino UNO.

![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/arduino_uno.jpg)

Πρόκειται για μια πλακέτα με 14 ψηφιακές εισόδους – εξόδους, 6 εκ των οποίων είναι PWM ( Pulse Width Modulation) και 6 αναλογικές εισόδους. 
	Η τάση λειτουργίας της είναι στα 6 Volt – 20 Volt με μέγιστο ρεύμα εξόδου τα 20 mA για κάθε pin εξόδου. 
	Έχει την ιδιότητα επικοινωνίας με υπολογιστή μέσω των σειριακών εισόδων – εξόδων ΤΧ και RX αλλά και με την θύρα High Speed.

Ο προγραμματισμός του μικροεπεξεργαστή γίνεται μέσω του περιβάλλοντος IDE  που προσφέρει ελεύθερα η κοινότητα Arduino. 
Τη γλώσσα προγραμματισμού αποτελεί μια ψευδογλώσσα μορφής C++ όπου γίνεται compile μέσω του περιβάλλοντος και έπειτα φορτώνεται στη μνήμη του μικροεπεξεργαστή. Ο κώδικας είναι σε μια συνεχή επανάληψη, ελέγχοντας τα pins εισόδου και ανταποκρίνεται ανάλογα στα pin εξόδου από τη στιγμή που εφαρμόζεται τάση λειτουργίας.

Τα μέρη που αποτελούν το κυκλώμα είναι :

* πλακέτα Arduino UNO 

* RGB Led Common Cathode 5 mm  
![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/LED.png)

* Integrated circuit 74LS47 

![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/ic7447.jpg)

* Seven Segment Led display 56 mm 

![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/7segment.jpg)

 Η τελική κατασκευή έχει την παρακάτω μορφή 
![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/arduino_shut.jpg)

η ηλεκτρική σύνδεση των ηλεκτρονικών μερών είναι η ακόλουθη και σχεδιάστηκε με το πρόγραμμα  fritzing
	
![](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Images/schematic.jpg)

 τα  manuals  των ηλεκτρονικών μερών δίνονται παρακάτω

[LS4774](http://www.ti.com/lit/ds/symlink/sn5447a.pdf)

[7 segment LED display](http://www.signal.com.tr/pdf/cat/OPD-S23010LB-BW.pdf)

[RGB Led 5mm](http://proto-pic.co.uk/content/datasheets/5mm_RGB_led_common_cathodeDatasheet.pdf)


