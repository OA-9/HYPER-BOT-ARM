# HYPER-BOT-ARM

## SO-101 Training Setup (Windows 11 + RTX 4060 + MuJoCo)

Documentation complète de mise en place du projet robotique basé sur le bras **SO-101** en simulation **MuJoCo**, avec environnement GPU NVIDIA pour futur entraînement RL.

---

# Référence du projet utilisé

Base utilisée :

**ggand0 / pick-101**

Le dépôt fournit :

- Modèle MuJoCo du bras SO-101
- Environnements de manipulation
- Scripts de test
- Scripts d'entraînement RL
- Démonstration pick / lift

---

# Configuration matérielle

- OS : Windows 11
- GPU : NVIDIA RTX 4060 Laptop GPU
- Python : 3.11
- Shell : PowerShell
- MuJoCo : installé localement

---

# Objectif du projet

Créer un pipeline complet :

1. Simulation du bras SO-101
2. Validation des mouvements
3. Entraînement RL
4. Transfert futur vers robot réel
5. Intégration future dans HYPER-BOT

---

# État actuel validé

Fonctionnel :

- Viewer MuJoCo OK
- Modèle SO-101 chargé
- Assets / meshes OK
- PyTorch CUDA OK
- Test pick réussi

Résultat :

Result: SUCCESS

---

# Installation complète

## Aller dans le projet

```powershell
cd "C:\Users\Username\Desktop\RobotArmBuild\SO-101 training\pick-101"
```

## Créer le venv

```powershell
py -3.11 -m venv venv
```

## Activer

```powershell
.\venv\Scripts\Activate.ps1
```

## Mise à jour pip

```powershell
python -m pip install -U pip setuptools wheel
```

---

# Dépendances Git

```powershell
git submodule update --init --recursive
git lfs pull
```

---

# Modifications apportées au dépôt original

Le dépôt original était orienté AMD / ROCm.

Adaptation faite pour NVIDIA CUDA :

## Suppressions dans pyproject.toml

- pytorch-triton-rocm
- index pytorch-rocm

## Versions conservées

```toml
torch>=2.6.0
torchvision>=0.21.0
torchaudio>=2.6.0
```

---

# Installation GPU CUDA

```powershell
pip uninstall -y torch torchvision torchaudio
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0+cu124 --index-url https://download.pytorch.org/whl/cu124
```

---

# Vérification GPU

```powershell
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available())"
```

Résultat attendu :

```text
2.6.0+cu124
True
```

---

# Installation projet

```powershell
pip install -e . --no-deps
```

---

# Vérification MuJoCo

```powershell
python -c "import mujoco; print(mujoco.__version__)"
```

---

# Lancement du test pick

```powershell
$env:PYTHONPATH="."
python tests/test_topdown_pick.py --viewer
```

---

# Résultat validé

Séquence réussie :

1. Move above cube
2. Move down
3. Close gripper
4. Contact detect
5. Grasp
6. Lift
7. Hold

Résultat :

```text
Result: SUCCESS
```

---

# Arborescence utile

## Configs

- configs/default.yaml
- configs/pick_place.yaml
- configs/image_based/
- configs/state_based/

## Environnements

- src/envs/lift_cube.py
- src/envs/pick_cube.py
- src/envs/pick_cube_goal.py

## Training

- src/training/train_image_rl.py
- src/training/workspace.py
- src/training/eval_checkpoint.py

---

# Routine quotidienne

```powershell
cd "C:\Users\Username\Desktop\RobotArmBuild\SO-101 training\pick-101"
.\venv\Scripts\Activate.ps1
$env:PYTHONPATH="."
```

---

# Prochaines étapes

## Court terme

- Tester entraînement state_based
- Vérifier logs TensorBoard
- Premier run SAC

## Moyen terme

- Reach task custom
- Grasp task custom
- Curriculum learning

## Long terme

- Sim2Real
- Bras réel SO-101
- Intégration HYPER-BOT

---

# Problèmes déjà résolus

## pytorch-triton-rocm

Cause : dépendance AMD

Résolu : supprimé

## robobase

Cause : submodule local

Résolu : init submodule

## Torch CPU

Cause : mauvaise wheel

Résolu : wheel CUDA forcée

## mujoco missing

Cause : script lancé hors venv

Résolu : activation venv

---

# Notes personnelles

Toujours vérifier :

- prompt avec (venv)
- torch.cuda.is_available() = True
- PYTHONPATH="."

Ne pas réinstaller torch au hasard.

---

# Auteur setup

Projet personnalisé HYPER-BOT-ARM basé sur pick-101.
