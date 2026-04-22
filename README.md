# HYPER-BOT-ARM

# SO-101 Training Setup (Windows 11 + RTX 4060 + MuJoCo)

Ce document décrit la procédure utilisée pour faire fonctionner le projet de simulation et de manipulation du bras **SO-101** sous **MuJoCo** sur mon PC.

## Référence du projet utilisé

Ce travail s’appuie sur le dépôt :

- **ggand0 / pick-101**

Ce dépôt fournit :
- un modèle MuJoCo du bras SO-101
- des environnements de manipulation
- des scripts de test
- des scripts d’entraînement RL

---

## Machine utilisée

- **OS** : Windows 11
- **GPU** : NVIDIA RTX 4060 Laptop GPU
- **Python** : 3.11
- **Shell** : PowerShell
- **MuJoCo** : installé localement

---

## État actuel

À ce stade, le projet :
- charge correctement dans MuJoCo
- affiche le bras dans le viewer
- exécute avec succès le test `test_topdown_pick.py`
- détecte le GPU avec PyTorch CUDA
- réussit un pick + lift dans la simulation

---

## Arborescence utile repérée

### Configs

Contenu observé :

default.yaml
pick_place.yaml
image_based/
state_based/
_legacy/
Environnements

Commande :

dir src\envs

Contenu observé :

lift_cube.py
lift_cube_cartesian.py
pick_cube.py
pick_cube_goal.py
Entraînement

Commande :

dir src\training

Contenu observé :

train_image_rl.py
eval_checkpoint.py
workspace.py
so101_factory.py
config_loader.py
Préparation de l’environnement Python
1. Aller dans le dossier du projet
cd "C:\Users\FuNki\Desktop\RobotArmBuild\SO-101 training\pick-101"
2. Créer un environnement virtuel
py -3.11 -m venv venv
3. Activer le venv
.\venv\Scripts\Activate.ps1

Si PowerShell bloque l’activation :

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
Mise à jour des outils Python
python -m pip install -U pip setuptools wheel
Récupération des dépendances Git
Initialiser les submodules
git submodule update --init --recursive
Récupérer les fichiers Git LFS
git lfs pull
Modifications apportées au projet d’origine

Le dépôt d’origine était orienté ROCm / AMD, alors que la machine utilisée ici est en NVIDIA / CUDA.

1. Suppression de la dépendance ROCm dans pyproject.toml

Ligne supprimée :

"pytorch-triton-rocm>=3.2.0",
2. Suppression des sources uv liées à ROCm

Sections supprimées :

torch = [
    { index = "pytorch-rocm" },
]
torchvision = [
    { index = "pytorch-rocm" },
]
torchaudio = [
    { index = "pytorch-rocm" },
]
pytorch-triton-rocm = [
    { index = "pytorch-rocm" },
]

[[tool.uv.index]]
name = "pytorch-rocm"
url = "https://download.pytorch.org/whl/rocm6.4"
explicit = true
3. Ajustement des versions PyTorch dans pyproject.toml

Le projet demandait initialement :

"torch>=2.8.0",
"torchvision>=0.23.0",
"torchaudio>=2.8.0",

Pour conserver une version CUDA fonctionnelle sur cette machine, utiliser :

"torch>=2.6.0",
"torchvision>=0.21.0",
"torchaudio>=2.6.0",
4. Gestion de robobase

Le projet référence robobase via un submodule local.
Comme pip ne gère pas [tool.uv.sources] comme uv, il faut éviter que pip cherche robobase sur PyPI si cela provoque une erreur.

Installation de PyTorch CUDA

Le projet a fini par installer une version CPU-only de PyTorch, donc il a fallu forcer une version CUDA compatible NVIDIA.

Désinstaller les versions déjà présentes
pip uninstall -y torch torchvision torchaudio
Installer la version CUDA fonctionnelle
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0+cu124 --index-url https://download.pytorch.org/whl/cu124
Vérifier le GPU
python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'no gpu')"

Résultat attendu :

2.6.0+cu124
True
NVIDIA GeForce RTX 4060 Laptop GPU
Installation du projet

Une fois les dépendances CUDA installées, installation du projet sans réécrire les dépendances :

pip install -e . --no-deps

Selon les cas, un simple :

pip install -e .

peut fonctionner, mais il risque de réinstaller une version CPU-only de PyTorch si les contraintes du pyproject.toml ne sont pas corrigées.

Vérification de MuJoCo
python -c "import mujoco; print(mujoco.__version__)"
Commandes utiles de lancement
Lancer le test avec viewer
$env:PYTHONPATH="."
python tests/test_topdown_pick.py --viewer
Lancer le test sans viewer
python tests/test_topdown_pick.py
Résultat obtenu

Le test test_topdown_pick.py fonctionne correctement.

Séquence observée :

déplacement au-dessus du cube
descente vers le cube
fermeture du gripper
détection du contact
grasp
lift
maintien

Résultat final :

Result: SUCCESS
Problèmes rencontrés et solutions
1. Erreur pytorch-triton-rocm

Cause :

dépendance prévue pour AMD / ROCm

Solution :

supprimer la dépendance ROCm du pyproject.toml
2. Erreur No matching distribution found for robobase

Cause :

pip ne comprend pas [tool.uv.sources] comme uv

Solution :

utiliser le submodule local
installer le projet proprement
au besoin installer avec --no-deps
3. PyTorch installé en version CPU

Cause :

le projet a tiré une wheel CPU au lieu d’une build CUDA

Solution :

pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0+cu124 --index-url https://download.pytorch.org/whl/cu124
4. Erreur No module named 'mujoco'

Cause :

lancement du script hors venv

Solution :

réactiver le venv :
.\venv\Scripts\Activate.ps1
Routine de démarrage recommandée

À chaque nouvelle session PowerShell :

cd "C:\Users\FuNki\Desktop\RobotArmBuild\SO-101 training\pick-101"
.\venv\Scripts\Activate.ps1
$env:PYTHONPATH="."

Puis lancer les scripts voulus.

État actuel du projet
Validé
installation fonctionnelle
viewer MuJoCo OK
modèle SO-101 OK
test de pick OK
GPU PyTorch OK
Étapes suivantes
identifier le bon script d’entraînement state-based
faire un run court de validation
observer les logs et checkpoints
ensuite lancer un vrai entraînement
Commande :
```powershell
dir configs
