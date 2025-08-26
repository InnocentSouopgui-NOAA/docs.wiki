# 🧬 Perl Usage in a Minimal OS Environment

To maintain a lean OS image—minimizing downtime and staying within system maintenance windows—system administrators have included only essential Perl modules. Among these is `cpan`, which allows users to install additional packages within their project space.

Users are encouraged to choose one of the following approaches:

---

## 1️⃣ Install and Manage a Personal Perl Distribution

Use tools like [`perlbrew`](https://perlbrew.pl) to install and manage a custom Perl environment in your project space.

---

## 2️⃣ Use the System-Installed Perl and Install Modules Locally

This option requires setting up a few environment variables so Perl knows where to find and install user-specific modules.

### 🔧 One-Time Setup

Create a local Perl module tree:

```bash
USER_PERL5_ROOT=/path/to/your/perl/root
mkdir -p ${USER_PERL5_ROOT}/lib/perl5 ${USER_PERL5_ROOT}/bin ${USER_PERL5_ROOT}/man
```

`USER_PERL5_ROOT` should point to the root directory where your Perl tools and modules will reside.

---

### 🔁 Per-Session Environment Setup

Set the necessary environment variables:

```bash
# Define the user’s Perl root
USER_PERL5_ROOT=/path/to/your/perl/root

# Tell Perl where to find user-installed modules
export PERL5LIB=${USER_PERL5_ROOT}/lib/perl5

# Ensure user-local binaries are accessible
export PATH="${USER_PERL5_ROOT}/bin:$PATH"

# Configure Perl installation paths
export PERL_LOCAL_LIB_ROOT="${USER_PERL5_ROOT}"
export PERL_MB_OPT="--install_base ${USER_PERL5_ROOT}"
export PERL_MM_OPT="INSTALL_BASE=${USER_PERL5_ROOT}"

# Alias cpan to install modules in user space
alias cpan="PERL_MM_OPT=INSTALL_BASE=${USER_PERL5_ROOT} PERL5LIB=${USER_PERL5_ROOT}/lib/perl5 PATH=${USER_PERL5_ROOT}/bin:${PATH} cpan"
```

---

### 📦 Installing Missing Modules

Ensure the environment variables above are set, then install modules using:

```bash
cpan Module::Path
```

> **Note**: Frontend nodes may have more modules than compute nodes. If a module appears installed but fails during job execution, force reinstallation:

```bash
cpan -f -i Module::Path
```

---

## 🧪 Optional: Perl Virtual Environment Helper

A helper script is available to streamline setup if you prefer using the system Perl with local module installation. This script initializes a virtual environment that can be activated and deactivated.

### 🚀 Initialize (One-Time Setup)

```bash
/home/Innocent.Souopgui/utilities/perl_venv_create.sh /path/to/your/perl/root
```

This creates a module and a pair of scripts (`activate` and `deactivate`) for managing the environment. Internally, these scripts load and unload the module.

---

### ✅ Activate the Environment

```bash
source /path/to/your/perl/root/bin/activate
```

Use Perl as usual. Install modules with `cpan` or `cpanm`, and use `cpan -f -i` if needed to ensure compatibility across nodes.

---

### 🧹 Deactivate the Environment

```bash
source /path/to/your/perl/root/bin/deactivate
```

> **Reminder**: The virtual environment must be activated before installing or using modules. Deactivating it afterward helps maintain a clean and predictable environment.

---

## 📌 Notes

- This virtual environment setup is intended as a helpful guide, not an officially supported process.
- Several users have successfully adopted it and found it useful for managing Perl modules in cluster environments.