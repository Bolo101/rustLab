# Issue 7: Python Classes, Modules & Environments + NixOS Networking, Users & Secrets

**Cycle 3 · Week A.** Two cycles in, your scripts are single files and your NixOS box is one machine. This week removes both limits. Python side: classes, modules, and virtual environments — the trio that turns scripts into projects and makes `pip` sane. NixOS side: declarative networking, user management, and secrets — the trio that turns "my machine" into "my fleet, reproducible." Nothing repeats Issues 1–6; today's topics are all new ground.

---

## Progress

| Week | Topics | Status |
|---|---|---|
| Issue 6 (Week C) | Review & Synthesis — Cycle 2 recap | ✅ Done |
| **Issue 7 (Week A, Cycle 3)** | **Python classes/modules/venv + NixOS networking/users/secrets** | 📍 You are here |
| Issue 8 (Week B) | Rust traits, generics & lifetimes intro + Debian services deep dive, journald, log rotation | Up next |

---

# Part 1 — Python: Classes, Modules & Virtual Environments

## Core Concepts

Three pain points arrive the moment a script grows past ~100 lines: data and functions that belong together get scattered (fix: classes), code gets too long for one file (fix: modules), and installing packages system-wide breaks other projects or the OS's own Python (fix: virtual environments). These three are the difference between "I wrote a script" and "I maintain a project." Use cases: a config-file parser library, a CLI tool with several commands, anything you'd share on GitHub.

## E-Learning Knowledge

### Step 1 — Classes: bundling data with behavior

```python
class Package:
    def __init__(self, name, version):     # constructor, runs on Package("htop", ...)
        self.name = name                   # self = this instance
        self.version = version

    def describe(self):                    # a method: function on the instance
        return f"{self.name} {self.version}"

    def __repr__(self):                    # special method: how print() shows it
        return f"Package({self.name!r})"

pkg = Package("htop", "3.3.0")
print(pkg.describe())      # htop 3.3.0
print(pkg)                 # Package('htop')
print(pkg.name)            # attribute access, no getter needed
```

`__init__` sets up state; every method takes `self` as first parameter; double-underscore ("dunder") methods hook into Python's syntax (`__repr__` for printing, `__len__` for `len()`, `__eq__` for `==`).

### Step 2 — Inheritance and composition, briefly

```python
class Service:
    def __init__(self, name):
        self.name = name
    def status(self):
        return f"{self.name}: unknown"

class WebService(Service):                 # inherits from Service
    def status(self):                      # override
        return f"{self.name}: active (running)"

nginx = WebService("nginx")
print(nginx.status())                      # nginx: active (running)
print(isinstance(nginx, Service))          # True
```

Prefer *composition* (an object holding another object) over deep inheritance trees; inheritance shines for small hierarchies like the above. Python also supports dataclasses for the common "just hold data" case:

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

p = Point(1.0, 2.0)     # __init__ and __repr__ generated for you
```

### Step 3 — Modules: one file, one topic

```python
# file: textutil.py
def shout(text):
    return text.upper() + "!"

DEFAULT_LANG = "en"
```

```python
# file: main.py — same directory
import textutil                     # imports the whole module
print(textutil.shout("hello"))
from textutil import shout, DEFAULT_LANG   # import specific names
import textutil as tu               # alias — the conventional style for long names
```

A directory with an (optional) `__init__.py` and several modules is a *package*:

```
mytool/
├── mytool/
│   ├── __init__.py
│   ├── textutil.py
│   └── counter.py
└── main.py
```

Rule: `import mytool.textutil` — dots walk the directory tree.

### Step 4 — Virtual environments: isolated dependencies

```bash
python3 -m venv .venv          # create a venv in .venv/
source .venv/bin/activate      # activate (prompt gains (.venv))
pip install requests           # installs ONLY into .venv
pip freeze > requirements.txt  # snapshot exact versions
deactivate                     # back to system Python

# later, elsewhere:
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Why it matters: Debian's system Python is protected (PEP 668 — `pip install` fails with "externally-managed-environment" by design). The venv is the sanctioned answer, and `.venv/` goes in `.gitignore` — code is committed, environments are rebuilt from `requirements.txt`.

### Step 5 — Tying it together: a small structured project

```python
# mytool/counter.py
from collections import Counter

class WordCounter:
    def __init__(self, text):
        self.counts = Counter(text.lower().split())
    def top(self, n=5):
        return self.counts.most_common(n)
```

```python
# mytool/__init__.py
from .counter import WordCounter    # exposes mytool.WordCounter
```

```python
# main.py
from mytool import WordCounter

print(WordCounter(open("notes.txt").read()).top(3))
```

`collections.Counter` is the standard library's counting dict — it replaces the manual `.get(word, 0)` pattern from Issue 4 with `most_common()`. Structure: classes hold logic, modules split files, the venv pins dependencies.

## Quick Exercises

**Ex 1 — Class a package.** Extend the `Package` class with an `is_newer_than(self, other)` method comparing version strings like `"3.10"` vs `"3.9"` correctly (compare as tuples of ints, not strings).

<details><summary>Answer</summary>

```python
class Package:
    def __init__(self, name, version):
        self.name = name
        self.version = version

    def _parts(self):
        return tuple(int(x) for x in self.version.split("."))

    def is_newer_than(self, other):
        return self._parts() > other._parts()

a = Package("htop", "3.10")
b = Package("htop", "3.9")
print(a.is_newer_than(b))   # True
```
String comparison would say `"3.10" < "3.9"`; tuple-of-int comparison gets it right.

</details>

**Ex 2 — Dataclass refactor.** Rewrite `Point` as a dataclass and add a `distance_to(self, other)` method using `math.hypot`.

<details><summary>Answer</summary>

```python
from dataclasses import dataclass
import math

@dataclass
class Point:
    x: float
    y: float

    def distance_to(self, other):
        return math.hypot(self.x - other.x, self.y - other.y)

print(Point(0, 0).distance_to(Point(3, 4)))   # 5.0
```

</details>

**Ex 3 — Split a script into modules.** Take `wordfreq.py` from Issue 4 and split it into a package: `wordcount/counter.py` (the logic), `wordcount/__init__.py` (re-export), `main.py` (argument handling). Run it.

<details><summary>Answer</summary>

```
wordcount/counter.py:
def count_words(text):
    counts = {}
    for w in text.lower().split():
        counts[w] = counts.get(w, 0) + 1
    return counts

wordcount/__init__.py:
from .counter import count_words

main.py:
import sys
from wordcount import count_words

with open(sys.argv[1]) as f:
    for w, n in sorted(count_words(f.read()).items(), key=lambda kv: -kv[1])[:5]:
        print(f"{n:5}  {w}")
```

```bash
python3 main.py notes.txt
```

</details>

**Ex 4 — Venv discipline.** Create a venv, `pip install rich`, use it to pretty-print a table, snapshot requirements, then verify the package is invisible outside the venv.

<details><summary>Answer</summary>

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install rich
python3 -c "from rich.table import Table; from rich.console import Console; \
t = Table(); t.add_column('tool'); t.add_row('python'); t.add_row('nixos'); \
Console().print(t)"
pip freeze > requirements.txt
deactivate
pip show rich        # Package(s) not found — isolated, as intended
```

</details>

**Ex 5 — Counter cleanup.** Rewrite Ex 3's `count_words` using `collections.Counter` — it should shrink to one line of logic.

<details><summary>Answer</summary>

```python
from collections import Counter

def count_words(text):
    return Counter(text.lower().split())
```

`Counter` is a dict subclass; `.most_common(5)` does the sort-and-slice for you. Knowing the standard library beats writing the pattern by hand.

</details>

---

# Part 2 — NixOS: Networking, Users & Secrets

## Core Concepts

So far your `configuration.nix` managed packages and services. The next tier of a machine is: *how it's reachable* (networking, firewall, hostname), *who may use it* (declarative users and groups), and *what it must never leak* (secrets — passwords, API keys — which cannot just live in a git-committed config file). Declaring all three turns a machine's entire identity into one auditable file. Use cases: setting up a home server with fixed IP and SSH, managing several users on a family box, and keeping an API key out of your public dotfiles repo.

## E-Learning Knowledge

### Step 1 — Declarative networking

```nix
networking = {
  hostName = "mymachine";            # shows in the prompt and on the network
  # fixed IP via networkd (systemd's network manager):
  useNetworkd = true;
  interfaces."enp3s0" = {
    ipv4.addresses = [{
      address = "192.168.1.50";
      prefixLength = 24;
    }];
  };
  defaultGateway = "192.168.1.1";
  nameservers = [ "1.1.1.1" "9.9.9.9" ];

  firewall = {
    enable = true;                    # on by default; deny-incoming out of the box
    allowedTCPPorts = [ 22 80 ];      # the declarative ufw from Issue 6, Ex 3
    allowedUDPPorts = [ ];
  };
};
```

```bash
sudo nixos-rebuild switch
ip addr show                       # your static address is live
sudo nft list ruleset | head       # the generated firewall rules
```

Compare Debian (Issue 5): there the firewall was imperative `ufw` commands; here the same policy is eight lines that regenerate on every rebuild.

### Step 2 — Declarative users (properly this time)

Issue 1 touched users; here's the full model:

```nix
users = {
  mutableUsers = false;             # passwords ONLY from config — no drift
  users.mister = {
    isNormalUser = true;
    description = "Mister paper";
    extraGroups = [ "wheel" "networkmanager" "docker" ];
    openssh.authorizedKeys.keys = [
      "ssh-ed25519 AAAA... mister@laptop"   # key-based SSH, no password needed
    ];
  };
  users.backup-bot = {
    isSystemUser = true;            # no login shell, for services
    group = "backup-bot";
  };
};
```

`mutableUsers = false` is the strong version of declarative: nobody can `passwd` their way off-config. SSH keys in config mean password auth can be off entirely (ties back to Issue 5's hardening).

### Step 3 — The secrets problem

Here's the trap: `configuration.nix` is world-readable and belongs in git. A password written directly in it:

```nix
# ❌ BAD — this string lands in /nix/store, world-readable, and in your repo
users.users.mister.hashedPassword = "$6$rounds=...";
```

is stored in the Nix store (`/nix/store/...-etc-...`), readable by every local user, and pushed to any remote. The built-in partial fix:

```nix
# ✅ acceptable: password set imperatively ONCE, outside the store
users.mutableUsers = true;    # (or use initialHashedPassword, below)
users.users.mister.initialHashedPassword = "$6$...";
```

`initialHashedPassword` is applied only on first activation and can be changed later with `passwd` — the hash lives in `/etc/shadow`, not the store. For API keys and full secrets, the ecosystem answer is `sops-nix` or `agenix`: secrets are encrypted files (GPG/age keys) that only decrypt at activation time on the target machine.

### Step 4 — Secrets with age, the manual-but-clear way

```bash
nix-shell -p age
age-keygen -o ~/.config/age/keys.txt      # your private key — keep it OFF the repo
age-keygen -y ~/.config/age/keys.txt      # the public key
# encrypt a secret to yourself:
echo "MY_API_KEY=abc123" | age -r <public-key> -o api-key.txt.age
# decrypt (only your key can):
age -d -i ~/.config/age/keys.txt api-key.txt.age
```

`sops-nix` automates this at rebuild time: encrypted file in git → decrypted to `/run/secrets/api-key` at activation, readable only by root or the service user you specify. The workflow to remember: *plain secret never touches the repo; ciphertext + key do.*

### Step 5 — One config, many machines (multi-host layout)

The moment you have two machines, structure the config like a project (Python this week has the same lesson):

```
nixos-config/
├── flake.nix
├── common.nix          # shared: packages, ssh, users base
├── hosts/
│   ├── server/
│   │   ├── configuration.nix    # static IP, nginx, no desktop
│   │   └── hardware.nix
│   └── laptop/
│       └── configuration.nix    # DHCP, desktop, wifi
└── secrets/
    └── api-key.txt.age          # encrypted, safe in git
```

```nix
# flake.nix (excerpt) — two hosts from shared modules
outputs = { self, nixpkgs }: {
  nixosConfigurations = {
    server = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [ ./common.nix ./hosts/server/configuration.nix ];
    };
    laptop = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [ ./common.nix ./hosts/laptop/configuration.nix ];
    };
  };
};
```

`common.nix` carries what's true everywhere; host files carry what's true there. This is the same "shared module + per-environment override" shape as Python's package structure.

## Quick Exercises

**Ex 1 — Static address.** Set a fixed IP `192.168.1.50/24` with gateway `192.168.1.1` on your wired interface (`ip link` to find its name), rebuild, and verify with `ip addr`.

<details><summary>Answer</summary>

```nix
networking.interfaces.enp3s0 = {       # use YOUR interface name from `ip link`
  ipv4.addresses = [{ address = "192.168.1.50"; prefixLength = 24; }];
};
networking.defaultGateway = "192.168.1.1";
networking.nameservers = [ "1.1.1.1" ];
```

```bash
sudo nixos-rebuild switch && ip addr show enp3s0
```
Caveat: do this on a machine you can reach physically or via a second IP — a bad network config can lock you out until rollback.

</details>

**Ex 2 — Firewall from config.** Allow ports 22 and 8080 declaratively, rebuild, verify with `nft` or `nixos-option`, then remove 8080 and confirm it closes on the next rebuild.

<details><summary>Answer</summary>

```nix
networking.firewall.allowedTCPPorts = [ 22 8080 ];
```

```bash
sudo nixos-rebuild switch
sudo nft list ruleset | grep 8080       # open
# edit config: remove 8080
sudo nixos-rebuild switch
sudo nft list ruleset | grep 8080       # gone
```
No `ufw` commands to remember — the list in the file is the state.

</details>

**Ex 3 — Key-only user.** Add a user `deploy` with `isSystemUser = true`, an SSH authorized key, and membership in a new `deploy` group; set `openssh.settings.PasswordAuthentication = false;` and test SSH in with the key.

<details><summary>Answer</summary>

```nix
users.groups.deploy = {};
users.users.deploy = {
  isSystemUser = true;
  group = "deploy";
  openssh.authorizedKeys.keys = [ "ssh-ed25519 AAAA... you@laptop" ];
};
services.openssh.settings.PasswordAuthentication = false;
```

```bash
sudo nixos-rebuild switch
ssh deploy@192.168.1.50     # logs in with the key, no password prompt
```

</details>

**Ex 4 — Find the leak.** Write a fake password into `configuration.nix` as `hashedPassword = "hunter2";`, rebuild, then find it with `grep -r hunter2 /nix/store/`. That's the leak — then delete it and explain where it should live instead.

<details><summary>Answer</summary>

```bash
sudo nixos-rebuild switch
grep -rl hunter2 /nix/store/ | head      # plaintext, world-readable store paths
```
Every store path is readable by all users, and the config file itself would go to git. Fix: `initialHashedPassword` (hash only, applied once, kept in `/etc/shadow` via passwd afterwards), or `sops-nix`/`agenix` for real secrets — ciphertext in git, plaintext only at activation.

</details>

**Ex 5 — Age round-trip.** Generate an age keypair, encrypt a file containing a fake API key to your public key, verify decryption works, and verify that deleting the private key makes decryption impossible.

<details><summary>Answer</summary>

```bash
nix-shell -p age
age-keygen -o /tmp/keys.txt
PUB=$(age-keygen -y /tmp/keys.txt)
echo "API_KEY=fake-123" | age -r "$PUB" -o secret.txt.age
age -d -i /tmp/keys.txt secret.txt.age      # prints the secret
rm /tmp/keys.txt
age -d -i /tmp/keys.txt secret.txt.age      # fails: no identity
```
That asymmetry *is* the security model: the repo holds `secret.txt.age`; only the machine holding the identity file can open it.

</details>

---

## Next Issue Preview

**Issue 8 (Week B) — Rust traits, generics & lifetimes + Debian services deep dive:** Rust's traits (shared behavior without inheritance), generics, and a gentle first look at lifetimes; on Debian, journald internals, log rotation with logrotate, and service debugging workflows. See you next Monday! 🚀
