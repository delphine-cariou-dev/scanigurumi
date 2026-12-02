# Scanigurumi

Transformer un objet réel en patron de crochet amigurumi.

On prend plusieurs photos d'un objet, on reconstruit sa forme 3D, puis on **calcule**
un patron (rangs, augmentations, diminutions) qu'on peut vraiment crocheter.

## Statut

Prototype Python en cours, construit pas à pas.

## Structure

```
src/scanigurumi/   code du moteur (maillage -> patron)
tests/             tests
data/meshes/       maillages de test (.obj)
notebooks/         explorations
```

## Installation

```bash
conda create -n scanigurumi python=3.11
conda activate scanigurumi
pip install -e ".[dev]"
```

## Notation

| FR | EN | Sens |
|---|---|---|
| cercle magique | magic ring (MR) | départ d'une pièce en rond |
| ms | sc | maille serrée |
| aug | inc | 2 ms dans la même maille |
| dim | dec | 2 mailles ensemble |

Exemple : `R2 : 6 aug (12)` — le total de mailles du rang entre parenthèses.
