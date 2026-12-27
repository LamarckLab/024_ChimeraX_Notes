<p align="left">
  <a href="./README_EN.md">Homepage</a>
</p>
<p align="right">
  <strong>English</strong> | <a href="../ChimeraX_Commands.md">中文</a>
</p>

## Lamarck &nbsp; &nbsp; &nbsp; 2025-08-26
#### Command reference for the ChimeraX command line
---

## Basic commands

> **01 Show the ChimeraX working directory**
```bash
pwd
```

> **02 Open a pdb file in the working directory**
```bash
open asu.pdb
```

> **03 Close a structure**
```bash
close #1     # close one structure
close all    # close every structure
```

> **04 Export the current selection**
```bash
save lamarck.pdb selectedOnly true
```

> **05 Export the structure as a png with a transparent background**
```bash
save lamarck.png transparentBackground true
```

> **06 Select residues on a chain**
```bash
select #1/A:100-200        # select a contiguous range
select #1/A:100,150,200    # select discrete residues
select ~sel                # invert the selection
```

> **07 Split a model by chain**
```bash
split #1
```

> **08 Delete residues to break a chain**
```bash
delete #1/C:72            # delete one residue
delete #1/C:72-78         # delete a contiguous range
delete #1/C:72,75,78      # delete discrete residues
```

> **09 Adjust transparency**

`target` sets what the transparency applies to; the percentage runs from 0 = opaque to 100 = invisible
```bash
transparency sel 60 target ac       # a = atom, c = cartoon; both are changed
transparency solvent 80 target a    # adjust the transparency of the waters
```

> **10 Show the crystallographic waters**

`solvent` is a built-in ChimeraX keyword, equivalent to `:HOH`
```bash
show solvent atoms             # show every water
hide solvent atoms             # hide the waters
delete solvent                 # remove the waters altogether
```

> **11 Select the ions in a structure**

```bash
select :CL                    # by residue name, free chloride ions only
select :ZN                    # zinc ions
select :NA,K,MG               # several at once, comma-separated
```

## Advanced commands

> **01 Find neighboring residues**
```bash
select zone #1/C:260-268 5    # select residues within 5 Å of the target segment
```

> **02 Superimpose model1 onto model2 (to inspect mutations or differences; the log reports the RMSD automatically)**

`mm` is the short form of `matchmaker`
```bash
mm #3 to #1
```

To pair chains manually: the default `pairing bb` picks only the single highest-scoring pair of chains, so a multi-chain complex needs `pairing ss` to state the pairs explicitly
```bash
mm #2/B,C to #1/A,B pairing ss    # #2/B onto #1/A and #2/C onto #1/B, both pairs fitted together
mm #2/B,C to #1/A,B pair ss bring #3    # move #3 along with #2
```
The two sides must name the same number of chains, matched in the order written. The whole of `#2` then moves as a rigid body; the named chains only determine which residues take part in the fit.

> **03 Cycle automatically through dozens of open structures**

`perframe` drives the cycling; `$1` is substituted with each number from `range` in turn
```bash
perframe "hide models; show #$1 models" range 1,24 interval 120   # 24 models, switching every 120 frames
perframe stop                                                     # stop cycling
```

> **04 Show only the waters around a region of interest**

`:<` selects residues by distance; with many waters, hide them all first and reveal only what is needed
```bash
hide solvent atoms
show (solvent & ligand :<4) atoms             # waters within 4 Å of the ligand
show (solvent & /A :<4 & /B :<4) atoms        # waters bridging the A/B chain interface
hbonds ligand restrict solvent reveal true    # ligand-water H-bonds; reveal displays the waters involved
```

##### [ChimeraX official documentation](https://www.cgl.ucsf.edu/chimerax/docs/user/index.html)
