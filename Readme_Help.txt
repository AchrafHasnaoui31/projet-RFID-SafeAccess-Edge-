Mini-projet RFID - SafeAccess Edge RFID
 3GINFO NTS - IoT 2026-2027

Contenu :
  SafeAccess_Edge_RFID_Achraf_Hasnaoui.pkt          Simulation Cisco Packet Tracer 9.0
  Compte_rendu_SafeAccess_Edge_...pdf  Compte rendu du projet
  code_firmware/                               Code JavaScript des lecteurs RFID
      smart_reader.js       lecteurs de porte (entree labo, salle serveurs)
      library_kiosk.js      borne d'emprunt / retour de livres
      library_inventory.js  lecteur d'inventaire sans fil de l'etagere

Acces au serveur IoT : Admin_PC > Web Browser > http://192.168.30.10
  utilisateur : iotlab    mot de passe : IoT@2026Lab

Test rapide (mode Realtime) :
  - Glisser Badge_Achraf_Admin (1001) sur Reader_Serveurs -> porte ouverte
  - Repasser le meme badge -> sortie ("AU REVOIR")
  - Bibliotheque (attendre ~40 s la fin du DEMARRAGE de la borne) :
    poser Carte_Etudiant_Achraf (5001) puis un livre sur Kiosk_Biblio -> EMPRUNT OK
    reposer la carte puis le meme livre -> RETOUR OK
