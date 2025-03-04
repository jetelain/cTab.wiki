# Templates creation

You can create your own templates with [PLANOPS Maps (BETA)](https://maps-beta.plan-ops.fr/MessageTemplates).

# Import templates into mission

Templates have to be imported into the [`init.sqf`](https://community.bistudio.com/wiki/Event_Scripts#init.sqf) (or `initPlayerLocal.sqf`) file of the mission.

You have to import at least a MEDEVAC template. Importing a template disable the builtin templates.

Note: Templates are not synced across network, they are local only.