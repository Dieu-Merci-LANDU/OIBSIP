# EDA sur les ventes au détail 

**Rédigé par :** Dieu merci LANDU MANDIANGU  
**Filière :** Data Analytics  
**Task  1:**  Exploratory Data Analysis (Retail Sales)

## Aperçu du projet
Analyse exploratoire du jeu de données `retail_sales_dataset.csv` (1 000 transactions, 0 valeur manquante, 0 doublon) afin d'identifier les moteurs du chiffre d'affaires, la dynamique temporelle, les profils clients et la performance par catégorie.

## Résultats clés
- **Moteur du revenu** : `price_per_unit` est le principal levier de `total_amount` (**r = 0,85**), devant `quantity` (**r = 0,37**). L'âge a un impact linéaire quasi nul (**r = -0,06**).
- **Clients** : répartition équilibrée (**51,0 %** femmes / **49,0 %** hommes), paniers moyens proches et volume notable sur les **46-55 ans** (229 transactions).
- **Produits** : **Electronics** domine en chiffre d'affaires (**156 905**), **Clothing** en volume (**894** unités / 351 transactions) et **Beauty** en panier moyen (**467,48** / **143 515**).
- **Saisonnalité & vigilance** : pic mensuel en **2023-05** (**53 150**). **2024 (1 530)** est incomplet dans le fichier et doit être exclu des comparaisons de performance.

## Recommandations commerciales
1. **Valoriser le panier par le mix prix/offre** : privilégier bundles, options et gammes premium (Electronics, Beauty) plutôt que des remises massives sur le volume.
2. **Caler les campagnes sur la saisonnalité et les rayons** : anticiper **2023-05** et la fin d'année, activer des coffrets/relances sur Beauty et des lots sur Clothing, tout en sécurisant la collecte en début d'année.
3. **Marketing unisexe, ciblage d'âge fin** : garder une approche neutre sur le genre et adapter l'angle selon l'âge en contrôlant l'effectif.
## Arborescence
```text
OIBSIP/DataAnalytics-L1-EDARetailSales/
├── README.md
├── Tache1_EDA_Ventes_Detail.ipynb
├── retail_sales_dataset.csv
└── assets/
    ├── audit_donnees.png
    ├── ventes_mensuelles.png
    ├── top_categories.png
    └── profil_clients.png
```
## Visuels clés

![Audit et inspection des données](assets/audit_donnees.png)

![Évolution mensuelle et trimestrielle des ventes](assets/ventes_mensuelles.png)

![Analyse par catégorie de produits](assets/top_categories.png)

![Profil démographique des clients](assets/profil_clients.png)
## Contenu du dossier
- `Tache1_EDA_Ventes_Detail.ipynb` : notebook complet (nettoyage, stats, séries temporelles, corrélations, croisement catégorie × âge, synthèse produits, conclusion).
- `retail_sales_dataset.csv` : jeu de données source.
- `README.md` : documentation du projet.
