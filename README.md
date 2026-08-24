# DReSS

## DReSS: A Training-Free Design-Reflect-Select-Salvage Framework for Multi-Step Garment Image Editing

**DReSS：面向多步骤服装图像编辑的无需训练设计-反思-选择-补救框架**

This repository hosts the project page for **DReSS**.  
Code and additional materials will be released here.

DReSS (**D**esign, **Re**flect, **S**elect, and **S**alvage) is a training-free,
model-agnostic framework for multi-step garment image editing. It generates
multiple prompt-organized candidates, evaluates them at the atomic-edit level
with a vision-language model, selects the strongest result, and triggers
conservative salvage only when clear failures remain.

## Teaser Figures

### Framework Overview

![DReSS framework overview](docs/img/Fig.%201.%20Overview%20of%20the%20DReSS%20framework.svg)

### Evaluation Data Construction

![Evaluation data construction](docs/img/Fig.%202.%20Overview%20of%20evaluation%20data%20construction%20based%20on%20atomic%20garment-editing%20re-quirements.svg)

### Qualitative Comparison

![Qualitative comparison](docs/img/Fig.%203.%20Qualitative%20comparison%20among%20FLUX.1%20Kontext,%20ReVISE-Seq*,%20RePlan,%20and%20DReSS.%20Green%20boxes%20indicate%20correctly%20completed%20atomic%20edits,%20mint%20boxes%20indicate%20par-tially%20completed%20edits,%20and%20red%20boxes%20indicate%20missing%20or%20incorrectly%20edited%20atoms.svg)

### Quantitative Results

![Quantitative comparison](docs/img/Fig.%204.%20Quantitative%20comparison%20across%20garment%20categories,%20atomic-load%20levels,%20and%20opera-tion%20types.%20(a)%20Results%20on%20CB-450%20by%20garment%20category.%20(b)%20Results%20on%20AL-400%20by%20atomic%20load.%20(c)%20Results%20on%20SS-600%20by%20operation%20type.svg)

## Status

The repository is currently being prepared for public release. The full code,
configs, and reproducibility materials will be organized and released after
paper processing is complete.
