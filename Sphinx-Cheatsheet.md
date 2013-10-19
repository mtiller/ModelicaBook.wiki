You can do all kinds of things with Sphinx and reStructuredText.  So much so, in fact, that it is hard to find the specific features needed for a particular project.  This cheatsheet focuses on things needed for this project.

* Source

```
.. literalinclude:: /ModelicaByExample/...
   :language: modelica
   :lines: 2-
   :emphasize-lines: 12,15-18

Or inlined for ``keywords`` using double backquotes.
```

* Cross Reference Marker

```
.. _name-to-ref:

Mention :ref:`name-to-ref`
```

* Math

```
.. math:: \dot{x} - (1-x)

which includes the variable :math:`x`.
```
A very complete summary of available options can be found [here](http://openalea.gforge.inria.fr/doc/openalea/doc/_build/html/source/sphinx/rest_syntax.html).