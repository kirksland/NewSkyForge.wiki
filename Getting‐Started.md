# Getting Started

## Purpose

SkyForge is a Python package for Houdini.  
It is designed to be used in **development mode**, directly from source, to allow fast iteration
on tools and Viewer States.

---

## Installation (Development Setup)

1. Clone the SkyForge repository into your houdini pref path.

Restart Houdini after setting this up.

---

## Quick Test

In Houdini's Python Shell:

```python
import skyforge
import skyforge.dev
skyforge.dev.reload_skyforge()
