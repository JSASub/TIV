# Inspection visuelle des blocs — JSA Subaquatique St-Astier

Page web pour remplir sur smartphone la fiche d'inspection visuelle annuelle (TIV) des blocs du club :
identification du bloc (n° club, pression de gonflage 200 / 230 bar, volume, requalification),
5 contrôles (extérieur, intérieur, tampons 1 et 2 du filetage, robinet), décision, signature du TIV,
PDF de la fiche (2 par A4), bilan de la saison et export CSV.

- Adresse : https://jsasub.github.io/TIV/
- Données : base Firebase du club (projet palanquees-jsas), branche `tiv_fiches`
- Connexion : mêmes comptes que l'application palanquées
- Règle Firebase nécessaire : `"tiv_fiches": { ".read": "auth != null", ".write": "auth != null" }`

Les étiquettes QR générées par la page sont propres à la JSAS : elles ouvrent la fiche TIV du club (https://jsasub.github.io/TIV/?bloc=N°). Elles ne sont pas liées à la FFESSM et ne remplacent pas la saisie sur tiv.ffessm.fr.
