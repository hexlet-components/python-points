<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-points">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# python-points

[![CI](https://github.com/hexlet-components/python-points/actions/workflows/pyci.yml/badge.svg)](https://github.com/hexlet-components/python-points/actions/workflows/pyci.yml)
[![Check](https://github.com/hexlet-components/python-points/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-points/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-points), образовательного проекта.

A SICP'ish Points implemented in Python using hexlet-pairs.

## Install

```shell
pip install hexlet-points
```

## Usage example

```python
>>> from hexlet import points
>>> p = points.make(100, 200)
>>> print(points.to_string(p))
(100, 200)
>>> points.get_x(p)
100
>>> points.get_y(p)
200
>>> points.get_quadrant(p)
1

```
