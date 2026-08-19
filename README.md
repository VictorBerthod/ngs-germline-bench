# ngs-germline-bench

Pipeline Nextflow DSL2 de variant calling germinal sur chromosome 20 humain, comparant trois callers de paradigmes différents et mesurant leur justesse contre le truth set GIAB HG002.

> **Statut : en construction.** Démarré le 19 août 2026. Ce dépôt suit une progression publique, phase par phase. La section Résultats est volontairement vide : aucun chiffre n'y sera écrit avant d'avoir été mesuré par le pipeline. L'état d'avancement réel est en bas de page.

## La question posée

À 30x de profondeur sur le chromosome 20, quel variant caller choisir, et à quel coût ?

La réponse ne peut pas être une opinion. Elle demande de mesurer, sur des données identiques, ce que chaque caller trouve et ce qu'il rate, en comparant sa sortie à une vérité terrain publiée.

## La démarche

Un pipeline dont on ne mesure pas la justesse n'est pas un livrable.

Trois callers sont exécutés sur exactement les mêmes lectures alignées, puis leurs sorties sont normalisées de façon identique et comparées au truth set GIAB HG002 v4.2.1 avec `hap.py`, en mode haplotype aware (moteur `vcfeval`) :

| Caller | Paradigme |
|---|---|
| GATK HaplotypeCaller | Réassemblage local d'haplotypes, modèle bayésien (PairHMM) |
| bcftools mpileup / call | Modèle bayésien par position sur le pileup |
| DeepVariant | Réseau de neurones convolutif sur images de pileup |

Deux points méthodologiques font la différence entre un benchmark juste et un benchmark décoratif :

**La normalisation.** Deux callers peuvent décrire le même indel de deux façons également valides en VCF. Sans décomposition des sites multialléliques et alignement à gauche, la comparaison compte cette différence de notation comme une erreur. Aucun outil ne le signale : les métriques sont simplement fausses.

**La restriction aux régions de haute confiance.** GIAB publie un fichier BED délimitant les régions où le truth set fait autorité. Compter des variants en dehors de ces régions produit des faux positifs qui n'en sont pas. Le pipeline restreint donc toute comparaison à ce périmètre, et le documente.

**La stratification.** Un F1 global masque l'essentiel. Les métriques sont donc recalculées par difficulté génomique, en utilisant les stratifications officielles GIAB : homopolymères, régions de faible complexité, duplications segmentaires. La question intéressante n'est pas quel caller gagne en moyenne, mais où chacun cesse d'être fiable.

## Architecture

```mermaid
flowchart TD
    A[samplesheet.csv] --> B[FASTQC]
    A --> C[FASTP<br/>trim qualité et adaptateurs]
    C --> D[BWA-MEM<br/>alignement GRCh38 chr20]
    D --> E[SAMTOOLS SORT + INDEX]
    E --> F[MARKDUPLICATES]
    F --> G[SAMTOOLS STATS]
    B --> M[MULTIQC]
    G --> M
    F --> H1[GATK HaplotypeCaller]
    F --> H2[bcftools mpileup / call]
    F --> H3[DeepVariant<br/>GPU]
    H1 --> I[Hard filters GATK]
    I --> J[bcftools norm<br/>décomposition et alignement à gauche]
    H2 --> J
    H3 --> J
    J --> K[hap.py vs GIAB HG002<br/>moteur vcfeval]
    J --> L[SnpEff<br/>annotation]
    K --> N[Rapport de benchmark<br/>global et stratifié]
```

## Résultats

Cette section accueillera le tableau precision / recall / F1 par caller et par type de variant, les métriques stratifiées par difficulté génomique, le temps d'exécution et le coût réel du run cloud en euros.

Elle est vide parce que le pipeline n'a pas encore tourné. Elle le restera jusqu'à ce qu'il ait tourné.

Les ordres de grandeur attendus, publiés dans la littérature pour un échantillon Illumina à 30x, sont un F1 supérieur à 0,98 sur les SNP et supérieur à 0,90 sur les indels. Des valeurs en dehors de ces bornes signaleraient une erreur dans le pipeline, pas une découverte.

## Stack technique

| Domaine | Choix |
|---|---|
| Orchestration | Nextflow DSL2, structure nf-core |
| Conteneurisation | Docker et Singularity / Apptainer, versions figées |
| Callers | GATK 4, bcftools, DeepVariant |
| Validation | hap.py avec moteur vcfeval, truth set GIAB HG002 v4.2.1 |
| Annotation | SnpEff |
| Intégration continue | GitHub Actions : lint nf-core et exécution du profil de test à chaque PR |
| Cloud | AWS Batch sur instances Spot, coût mesuré et publié |

## Données

Le pipeline s'appuie exclusivement sur des données publiques :

- Génome de référence GRCh38, jeu d'analyse sans contigs alternatifs, restreint au chromosome 20
- Lectures Illumina de l'échantillon HG002 (Genome in a Bottle, NIST), environ 30x
- Truth set GIAB HG002 v4.2.1 et son fichier BED de régions à haute confiance
- Stratifications génomiques GIAB

Aucune donnée n'est versionnée dans ce dépôt. Un script d'approvisionnement idempotent les récupère, avec vérification des sommes de contrôle. Les lectures sont extraites directement de l'archive publique par accès indexé à distance, ce qui ramène plusieurs dizaines de gigaoctets à quelques gigaoctets réellement téléchargés.

## Quickstart

Disponible à partir de la phase 2. Le pipeline exposera un profil de test réduit tournant en moins de dix minutes sur deux cœurs, afin que la reproduction ne demande ni GPU ni téléchargement massif.

## Documentation

Ces documents seront publiés au fil des phases :

| Document | Contenu |
|---|---|
| `docs/data-primer.md` | Les formats manipulés (FASTQ, BAM, VCF, BED), commentés sur les données réelles du projet |
| `docs/results.md` | Le cas pratique rédigé : protocole, résultats chiffrés, interprétation biologique |
| `docs/decisions.md` | Décisions techniques argumentées, dont celles qui s'écartent des recommandations par défaut |
| `docs/pipeline-walkthrough.md` | Chaque étape du pipeline : rôle, modèle sous-jacent, paramètres déterminants, vérifications |
| `docs/cloud.md` | Déploiement AWS Batch, politique IAM minimale, décomposition du coût |

## Limites assumées

Le périmètre est volontairement restreint, et ces limites sont des choix, pas des oublis :

- **Chromosome 20 uniquement.** C'est le périmètre standard des benchmarks GIAB, et le seul tenable sur une machine de bureau. Passer au génome entier ne change pas la méthode, seulement le temps de calcul.
- **Pas de recalibration des scores de qualité (BQSR).** Son apport est marginal sur des données Illumina récentes, et son coût en temps significatif.
- **Filtres durs plutôt que VQSR.** VQSR est instable sur un échantillon unique et une région restreinte. Ce choix est argumenté dans `docs/decisions.md`.
- **Variants germinaux, pas somatiques.** Le calling somatique demande un couple tumeur / normal et une logique différente.
- **Un seul échantillon.** Le joint calling multi échantillons est hors périmètre.

## Avancement

| Phase | Contenu | État |
|---|---|---|
| 0 | Socle outillage, formation Nextflow, squelette nf-core | En cours |
| 1 | Approvisionnement des données, lecture des formats | À venir |
| 2 | Contrôle qualité et alignement | À venir |
| 3 | Les trois callers | À venir |
| 4 | Normalisation et validation GIAB | À venir |
| 5 | Analyse et interprétation | À venir |
| 6 | Reproductibilité et intégration continue | À venir |
| 7 | Exécution sur AWS Batch | À venir |
| 8 | Documentation finale | À venir |

## Références

- Genome in a Bottle Consortium, NIST : truth sets de référence pour la validation de pipelines
- Krusche et al. 2019, *Best practices for benchmarking germline small-variant calls in human genomes*, Nature Biotechnology : la méthodologie appliquée ici
- Li H. 2013, algorithme BWA-MEM
- Poplin et al. 2018, *A universal SNP and small-indel variant caller using deep neural networks*, Nature Biotechnology : DeepVariant
- Van der Auwera et Ó Connor 2020, *Genomics in the Cloud*, O'Reilly : bonnes pratiques GATK
- nf-core : conventions et modules communautaires Nextflow

## Licence

MIT
