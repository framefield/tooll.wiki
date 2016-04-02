This topic is a collection of UX-issues in version v0.14. The became evident through working with the program or by observing other people learning it. Most of them don't affect the general approach and should be fixable with small efforts.

Problem: "Can't find the relevant operators"
------------
Solution:  Distinguish op instances:
- ~~"content groups" - contain content relevant for the current project~~
- ~~"functional operators" - library operators that have to work~~
- ~~"project-specific operators" ~~

Problem: Through experimentation of by accident, I break something
----------
Solutions:
- ~~Lock shared operators~~
- Highlight modified operators and provide easy method to restore previous versions
- Emphasize testing. maybe constantly run tests in the background

Problem: It's too easy to break a graph
-----------------
Solutions: 
- Prevent accidental changes to Operators that are locked
- ~~Make it harder to disconnect operators (e.g. by requiring an additional hot-key like shift or by making the drag-thumb smaller)~~
- ~~Highlight Connections before splitting them with a dragged Operator~~
- ~~Fix UNDO/REDO for complex operators like group/ungroup. ~~

Problem: The graphs look too chaotic (esp with multiple outputs)
-----------
Solutions:
- ~~Highlight connections leaving selected operators~~
- Clarify where connections end
- Rethink how Operators are snapped to multi-input (to prevent strange curved connects that should be snapped)
- Automatically rename Operators depending on Parameter-values
- ~~Add a comment-block-operator that describes what a group of snapped operators is supposed to do~~
- Rethink operator input & outputs position
- ~~Indicated which operators are evaluated (update-count indicator)~~
- Maybe provide fast thumbnails on hover
- Provide more space for graphic-network by only showing FFT/curve area when animated operators are selected
- ~~Properly show connections to non-relevant inputs~~
- Show thumnails for impages and maybe scenes operators
- ~~Explain wether an Name of an Operator is it's type of if it has been renamed (e.g. toggle between Itallic font-style)~~


Problem: my changes get lost because of crashes or missing saves
------------

Solution:
- Clearly indicate which operators are modified and not saved
- ~~Ask to save changes before exiting tool~~

Problem: Building up complex scenes is too non-intuitive
---------------
Solutions:
- ~~Improve navigation within scenes~~
- ~~Show and center selected~~
- ~~Transform Gizmo~~
- Improved Transform-Gizmo
- Pick Objects in 3d-view
- Highlight selection in 3d-view
- Flash selection in 3d-view

____

added _my-sub-page for discussion:
- [[FUII_neeca]]
