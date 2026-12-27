# Install and open a lesson notebook

To run the lesson computations, you need Julia 1.12 or a compatible newer
Julia 1.x release; follow the
[official Julia installation instructions](https://julialang.org/install/)
if needed. The blocks labelled `julia` below belong at the Julia prompt,
while terminal commands are labelled `sh`.

If you are working with a coding agent, the
[agent guide](../agents/index.md) connects setup with complete examples and an
optional skill for Codex or Claude Code.

## Create an environment

For a new analysis, install the registered release of TamerOp from Julia's
General registry. A Julia environment records the packages used by your
analysis so that you can reopen it with the same versions. Here we create
one in a folder called `tamerop-work` under your home directory.

```julia
import Pkg
workdir = joinpath(homedir(), "tamerop-work")
mkpath(workdir)
cd(workdir)
Pkg.activate(workdir)
Pkg.add("TamerOp")
```

`Pkg`, Julia's package manager, downloads TamerOp and its dependencies and
records them in `Project.toml` and `Manifest.toml`. Keep those files with your
work. Installation can take several minutes while Julia downloads dependencies
and precompiles code for later use. Once it finishes, later sessions can load
the package without repeating `Pkg.add`. Run `Pkg.status("TamerOp")` to see
which version you installed.

Check the installation with a small computation:

```julia
import TamerOp as OP
diagram = OP.cubical_persistence([0 0 0; 0 5 0; 0 0 0])
OP.finite_intervals(diagram; dim=1)
```

The result is `[(0, 5)]`. The outer squares surround a hole at zero, and the
central square fills it at five. The [ring lesson](../../tutorials/ring.ipynb)
develops the interpretation with figures.

## Open and run a notebook

Download the [executed ring notebook](../downloads/ring.ipynb), the
[square inspection notebook](../downloads/inspect_encoding.ipynb), or the
[guide from inputs to computed objects](../downloads/inputs_to_objects.ipynb).
Save the notebook in your `tamerop-work` folder.

Add the plotting and notebook packages to that environment:

```julia
import Pkg
workdir = joinpath(homedir(), "tamerop-work")
Pkg.activate(workdir)
Pkg.add(["CairoMakie", "IJulia"])
import IJulia
IJulia.notebook(dir=workdir)
```

IJulia connects Julia to the Jupyter notebook interface and can offer to
install Jupyter if it is missing. In the browser, open the notebook, select a
Julia kernel (the Julia process that runs its code), and run the cells from
the top. The first package load and figure may take longer while Julia
compiles them.

CairoMakie draws the static figures used in the main lesson. The square
lesson has an optional section explaining how to add WGLMakie and inspect
the example in a live Julia session.

If the kernel cannot find a package, activate your work folder in a cell
before the lesson's imports:

```julia
import Pkg
Pkg.activate("/absolute/path/to/tamerop-work")
```

Use your actual folder path. Keep `Project.toml` and `Manifest.toml` with the
notebook so you can reopen the environment. From a terminal in that folder,
`julia --project=.` also starts Julia with those packages selected.

## Update your installation

If you installed TamerOp from General, the following commands select the
newest release compatible with your environment. If `Pkg.status("TamerOp")`
shows `#main`, see [the development version](#try-the-development-version).

```julia
import Pkg
Pkg.activate(joinpath(homedir(), "tamerop-work"))
Pkg.update("TamerOp")
```

Restart Julia before loading the updated code. For an analysis you need to
reproduce, keep its environment files and use `Pkg.instantiate()` to recover
the recorded dependencies instead of updating them.

## Try the development version

This site is built from the library's `main` branch. Some examples may use
features listed as unreleased in the
[changelog](https://github.com/erikmnovak/TamerOp.jl/blob/main/CHANGELOG.md).
To try one of those features, start a fresh Julia session and install the
development version in a separate folder. This keeps your analysis in
`tamerop-work` on its recorded versions.

```julia
import Pkg
Pkg.activate(joinpath(homedir(), "tamerop-dev"))
Pkg.add(url="https://github.com/erikmnovak/TamerOp.jl", rev="main")
Pkg.status("TamerOp")
```

If the status shows the repository URL and `#main`, `Pkg.update("TamerOp")`
follows that branch. To switch an environment that tracks `main` back to
registered releases, activate it and run `Pkg.free("TamerOp")`. Restart
Julia before loading the new version.

## Read before running

In the [ring lesson](../../tutorials/ring.ipynb), nine squares appear at two
different thresholds. Before running the cells, use their assigned values
to predict when the hole forms and fills. The figures and returned interval
let you check that prediction as you read.
