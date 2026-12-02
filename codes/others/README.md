### YAML to Python object (dict)
```python
from pathlib import Path
import yaml


ROOT = Path(__file__).resolve().parents[1]
path: Path | str = ROOT / "configs" / "model.yaml"


with Path(path).open(encoding="utf-8") as file:
    config = yaml.safe_load(file)
```
