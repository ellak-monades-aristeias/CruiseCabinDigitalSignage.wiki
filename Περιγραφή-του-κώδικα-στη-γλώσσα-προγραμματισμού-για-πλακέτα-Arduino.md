Ο κώδικας όπου προέκυψε από την απαίτηση, υλοποίησης του βέλτιστου αλγορίθμου βασίζεται σε δύο συναρτήσεις ελέγχου του 7 segment LED dislay  και του RGB led. 


Αρχικά η πρώτη συνάρτηση, δίνει την δυνατότητα να ελεγχθεί το Led Display με 4 εξόδους από τη πλακέτα  arduino,  αντί των 7 όπου είναι οι φυσικές άνοδοι του led display και διευκολύνει την αντιστοιχία των αριθμών, στα δυο μετρικά συστήματα.

Ο κώδικας χρησιμοποιώντας το δυαδικό σύστημα αρίθμησης, από το 0000 όπου είναι  το 0 φτάνει μέχρι και το 1001 όπου είναι και το 9. 

[segment_control](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Software/Source-Code/segment_control.ino)

Η δεύτερη συνάρτηση προσδιορίζει το χρώμα του RGB led  με τη μέθοδο Pulse Width Modulation, χρησιμοποιώντας τις κατάλληλες εξόδους του arduino 

[color_control](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Software/Source-Code/color_adjustment.ino)

Από την στιγμή όπου γράφτηκαν αυτές οι συναρτήσεις και υπήρχε η αντιστοιχία του αριθμού των καμπινών με τον βέλτιστο αλγόριθμο αριθμού - χρώματος, γράφτηκε ο τελικός κώδικας. 

[Cabin_management](https://github.com/ellak-monades-aristeias/CruiseCabinDigitalSignage/blob/master/Software/Source-Code/Cabin_Management.ino)