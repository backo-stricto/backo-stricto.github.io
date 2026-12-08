+++
title = "Backo"
description = "ORM + RESTFul API + Storage abstraction + Custom code + RBAC/RLAC"

[extra.devlab.home]
layout = "wide"

[[extra.devlab.home.blocks]]
type = "hero"
eyebrow = "Backo 0.4.2+"
description = "Opensource backoffice low code in python"
image = "/images/backo-quickstart-800x400.gif"
actions = [
  { label = "Features", path = "@/features/_index.md" },
  { label = "Quickstart", path = "@/documentation/quickstart.md" },
  { label = "Documentation", path = "@/documentation/_index.md" },
]

[[extra.devlab.home.blocks]]
type = "learn"
eyebrow = "Features"
title = "This is low code"
description = "Describe rather than code your backend in python. Create only the  business logic."
items = [
  { kicker = "ORM", title = "Object-Relational Mapping", description = "Store data in collections with links between them.", path = "@/features/orm.md" },
  { kicker = "RESTFul API", title = "Application programming interface (API)", description = "Build the API following the REST design principles.", path = "@/features/restfull.md" },
  { kicker = "Storage abstraction", title = "Use major opensource databases", description = "Store data in most kinds of databases.", path = "@/features/database/_index.md" },
  { kicker = "RBAC - RLAC", title = "Precise right management", description = "Role-Based Access Control (RBAC) and Row-Level Access Control (RLAC) embedded.", path = "@/features/_index.md" },
]


[[extra.devlab.home.blocks]]
type = "workflow"
eyebrow = "Quickstart"
title = "From scratch to your backend"
items = [
  { title = "Install backo", description = "Install the python package." },
  { title = "backo_init", description = "Launch backo_init script and answers few questions. It will create all the necessary .py files." },
  { title = "main.py", description = "Launch main.py. You have your first running backend !" },
  { title = "Modify", description = "Edit and modify .py files to suit your needs." },
]


[[extra.devlab.home.blocks]]
type = "content"

+++

## Quick installation


{% <devlab.tabs sync="linux-windows" label="linux-windows"> %}
{% <devlab.tab name="Linux" value="linux" selected={true}> %}
{% <devlab.tabs sync="local-shell" label="Development server command"> %}
{% <devlab.tab name="simple" value="simple" selected={true}> %}
```bash
mkdir my_app
cd my_app
python3 -m venv .venv
source .venv/bin/activate

# With files and Sqlite3
pip install backo
```
{% </devlab.tab> %}
{% <devlab.tab name="mongoDB" value="mongo" selected={true}> %}
```bash
mkdir my_app
cd my_app
python3 -m venv .venv
source .venv/bin/activate

pip install 'backo[mongo]'
# WARNING : You must have a mongoDB available somewhere
```
{% </devlab.tab> %}
{% <devlab.tab name="postgres" value="postgres"> %}
```bash
mkdir my_app
cd my_app
python3 -m venv .venv
source .venv/bin/activate

pip install 'backo[postgres]'
# WARNING : You must have a postgres database available somewhere

```
{% </devlab.tab> %}
{% </devlab.tabs> %}
{% </devlab.tab> %}

{% <devlab.tab name="Windows" value="windows" > %}
{% <devlab.tabs sync="local-shell" label="Development server command"> %}
{% <devlab.tab name="simple" value="simple" selected={true}> %}
```powershell
mkdir my_app
cd my_app
python -m venv venv_dir
venv_dir\Scripts\activate

# With files and Sqlite3
pip install backo
```
{% </devlab.tab> %}
{% <devlab.tab name="mongoDB" value="mongo" selected={true}> %}
```powershell
mkdir my_app
cd my_app
python -m venv venv_dir
venv_dir\Scripts\activate

pip install 'backo[mongo]'
# WARNING : You must have a mongoDB available somewhere
```
{% </devlab.tab> %}
{% <devlab.tab name="postgres" value="postgres"> %}
```powershell
mkdir my_app
cd my_app
python -m venv venv_dir
venv_dir\Scripts\activate

pip install 'backo[postgres]'
# WARNING : You must have a postgres database available somewhere

```
{% </devlab.tab> %}
{% </devlab.tabs> %}
{% </devlab.tab> %}

{% </devlab.tabs> %}



