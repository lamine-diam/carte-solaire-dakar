# Potentiel solaire des grandes toitures, région de Dakar

Carte web : https://lamine-diam.github.io/carte-solaire-dakar/

## Méthode
J'ai croisé l'irradiation solaire (raster PVOUT du Global Solar Atlas) avec les emprises de bâtiments Open Buildings (environ 771 000). Je n'ai gardé que les toitures de 500 m² et plus (7 450), puis celles dont l'indice de confiance de détection est d'au moins 0,7 (7 226). Pour chaque toiture, j'ai lu la valeur d'irradiation au centroïde. J'ai supposé que 50 % de la surface est utilisable, avec 0,15 kWc par m² de panneau. La production annuelle est la puissance installable multipliée par la production spécifique annuelle. J'ai ensuite agrégé les résultats par département (outil de jointure par localisation, QGIS).

## Résultats
Environ 620 MWc installables et 1,07 TWh/an, sur 7 214 toitures rattachées à un département.

| Département | Toitures | Puissance (MWc) | Production (GWh/an) |
|---|---|---|---|
| Dakar | 3 831 | 303,4 | 526,1 |
| Rufisque | 1 895 | 181,3 | 312,7 |
| Pikine | 949 | 97,0 | 167,2 |
| Guédiawaye | 270 | 23,8 | 41,0 |
| Keur Massar | 269 | 14,2 | 24,7 |

## Limites
- C'est une estimation de potentiel, pas une simulation.
- L'orientation, l'inclinaison, l'ombrage et les obstacles ne sont pas pris en compte.
- Les emprises Open Buildings peuvent contenir des erreurs de détection.
- 12 toitures à cheval sur deux départements ne sont comptées dans aucun.
- Les hypothèses (50 %, 0,15 kWc/m²) pèsent directement sur les totaux.

## Sources
Global Solar Atlas (irradiation), Open Buildings (Google), limites administratives des départements. Traitement : QGIS. Carte web : qgis2web (Leaflet).
