# Kresmer Libraries Authoring Guide

## Intro

Kresmer drawings are composed from *drawing elements*: *network components* and *network links*. The drawing file itself does not contain any graphics. All graphics come from the component and link definitions, which are logically separated from the drawing data.

**Kresmer libraries** are XML-files where *network component* and *network link* class definitions are stored. Each library is a collection of such definitions. It also can contain the references to other libraries and import the necessary dependency-definitions from there.
