---
exclude_contributors:
  - Kyle Gerard Felker  # demonstrates the setting; credited only for two small review suggestions (#724)
---

# Using Codee to analyze Fortran code for correctness and modernization 

The Codee tool automatically analyzes your code line-by-line to identify and fix opportunities for correctness, modernization, security and optimization. 

## Load the tool

```bash linenums="1"
module use /soft/modulefiles
module load codee
```

See the [Codee documentation](https://docs.codee.com/), which includes quickstart guides.

## Known Issue

If you use `bear` as described in the [Codee documentation](https://docs.codee.com/), you may run into this error:

```console
> bear -- make
wrapper: failed with: gRPC call failed: failed to connect to all addresses; last error: UNKNOWN: HTTP proxy returned response code 403
```

This happens because of the HTTP proxy settings:

```bash linenums="1"
export HTTP_PROXY=http://proxy.alcf.anl.gov:3128 
export HTTPS_PROXY=http://proxy.alcf.anl.gov:3128 
export http_proxy=http://proxy.alcf.anl.gov:3128 
export https_proxy=http://proxy.alcf.anl.gov:3128
```

You can work around this by temporarily resetting these proxy settings:

```bash linenums="1"
unset HTTP_PROXY
unset HTTPS_PROXY
unset http_proxy
unset https_proxy
```

Afterward, you may need to set them again, for example to pull code from GitHub.
