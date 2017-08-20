NotPosDef error happens when stiffness matrix is not Positive Definite! 
Usual cause is instability of model, and usually there is a node in the model that is not connected to any element, also it is not Fixed to ground so it can freely move and makes the model unstable. To see what node is so, user can use ```PosdefChecker```:

```C#
using BriefFiniteElementNet.Controls;
using BriefFiniteElementNet.Validation;
using BriefFiniteElementNet;

...
var window = WpfTraceListener.CreateModelTrace(model);
PosdefChecker.CheckModel(model, LoadCase.DefaultLoadCase);
window.ShowDialog();
```
```PosdefChecker.CheckModel(Model model,LoadCase lc)``` have a parameter of type LocaCase because it is possible that model be not stable in a specific LoadCase (because of RigidElements).

After all user can fix nodes causing NotPosDef error using this code:
```C#
using BriefFiniteElementNet.Controls;
using BriefFiniteElementNet.Validation;
using BriefFiniteElementNet;

...

PosdefChecker.FixUnrestrainedDofs(model, LoadCase.DefaultLoadCase);
```