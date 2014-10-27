Modèle de la base de données prévus: 
![Database](https://raw.githubusercontent.com/camptocamp/c2cgeoportal/GeoMapFish2/doc/developer/database.png)

C'est une évolution du modèle de GeoMapFish V1 qui doit convenir à GeoMapFish V1, GeoMapFish V1 et au Luxambourg.

Les nouveaux éléments sont:
- Éclatement des layers dans des table spécifiques (La table LayerV1 va être utilisée uniquement par GeoMapFish V1).
- Ajout d'une table Interface pour pouvoir avoir de façon dynamique plusieurs interface sur une même application (Desktop, mobile, editing, routing, ...).
- Remplacement les colonnes contenant uniquement des informations pour une UI spécifique par un système de métadonnées, permettant de délier le modèle de la base d'une interface spécifique.

L'idée est donc de pouvoir mixer à volontiers plusieurs interfaces, et ce dans la continuité de GeoMapFish V1.