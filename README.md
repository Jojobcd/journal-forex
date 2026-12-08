# Journal Forex G10 : force relative des devises

**[▶ Ouvrir le journal](https://jojobcd.github.io/journal-forex/)** · **[Voir la vidéo explicative (3 min)](https://jojobcd.github.io/journal-forex/guide.mp4)**

Un journal de trading public, mis à jour chaque semaine, construit sur une méthode d'analyse fondamentale
**testée sur 26 ans de données** (2000-2026) et 45 paires de devises.

![Aperçu du journal](apercu.png)

---

## Le principe

On ne juge jamais une devise seule : on oppose la plus **forte** à la plus **faible**.
Chaque semaine, les 10 grandes devises (USD, EUR, GBP, JPY, CHF, AUD, NZD, CAD, NOK, SEK) reçoivent une note
de **-5 à +5** à partir de cinq critères :

| Critère | Poids |
|---|---|
| Croissance et emploi | 35 % |
| Politique de la banque centrale | 25 % |
| Inflation | 15 % |
| Écart de taux d'intérêt | 15 % |
| Risque et géopolitique | 10 % |

Un modèle quantitatif calcule la base, puis l'analyse de la semaine l'ajuste avec ce que les chiffres ne voient pas
encore : discours des banques centrales, données publiées récemment, géopolitique.

## Ce que contient le journal

- **La dernière analyse** : ce qui s'est passé dans le monde et l'effet sur les devises, avec les sources.
- **Mes prévisions de la semaine** : un avis sur chaque grande annonce, une prévision avec ses chances en pourcentage,
  puis le vrai résultat et un verdict (juste, à moitié, faux). Le score montre si les prévisions sont fiables.
- **La météo des devises** : les 10 monnaies classées de la plus solide à la plus fragile.
- **Les idées de la semaine** : les paires à étudier, avec ce qui les déclencherait et ce qui les annulerait.
- **Votre carnet de trades** : chacun note ses propres trades, enregistrés uniquement dans son navigateur.

![Les prévisions de la semaine](apercu-previsions.png)

## Ce que dit le backtest

Décisions mensuelles de 2000 à 2026, frais de transaction déduits, sans utiliser d'information qui n'était pas
encore publiée à la date de chaque décision.

| | Résultat |
|---|---|
| Mois gagnants (3 devises fortes contre 3 faibles) | 58 % |
| Ratio rendement/risque (Sharpe) | 0,59 sur 2000-2026 |
| Pire baisse | -11 % |
| Mieux que le hasard ? | Oui : aucun des 500 classements tirés au sort ne fait aussi bien |

**Avec honnêteté :**
- Ces chiffres sont un peu flatteurs : les poids actuels ont été choisis en connaissant le passé. Un test sans
  regard sur l'avenir donne un gain plus modeste.
- Un réseau de neurones (LSTM), une régression et des arbres de décision ont été testés contre la méthode :
  **aucun ne fait mieux**, et le LSTM est très instable.
- C'est un filtre pour choisir ses paires, pas une machine à gagner. Le point d'entrée et le stop viennent de votre
  propre analyse graphique.

## Participer

Le journal est ouvert à tous. Si vous notez vos trades, vous pouvez envoyer votre fichier de sauvegarde
(bouton « Télécharger une sauvegarde ») à l'auteur : les résultats de tous les participants servent à vérifier si
les idées marchent vraiment et à faire évoluer la méthode. Les fichiers reçus ne sont jamais publiés.

## Le code

Le code du modèle, du backtest et des analyses est **privé**. Ce dépôt ne contient que le journal public.
Pour en savoir plus sur le projet, contactez l'auteur via son profil GitHub.

## Avertissement

Ce n'est **pas un conseil financier**. Ce sont des analyses personnelles, avec leurs erreurs, notées et corrigées
semaine après semaine. Le trading de devises comporte un risque élevé de perte en capital.

## Auteur

**N'Dri Jaurès**, développeur full stack et analyste de données, Côte d'Ivoire · [@Jojobcd](https://github.com/Jojobcd)
