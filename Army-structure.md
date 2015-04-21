# Army Structure
The army is one of the main package of the model. Army is a package of the battlefield that defines : 
 - the army manager, unique object which basicaly update army components accordingly to their actual state,
 - the components.

Components are units, projectiles, buildings... inherited from abstract components FieldComp (for static comps) and Hiker (for moving comps)

They use effects to interact with each other, players and terrain.

They use actors to have a visual representation on the view.

![clic to enlarge](https://docs.google.com/drawings/d/10V6rg519NEIGFwVEBf-Jur_q0_TtO5umoI1LoSMwD_Q/pub?w=1215&h=874)
<img src="https://docs.google.com/drawings/d/10V6rg519NEIGFwVEBf-Jur_q0_TtO5umoI1LoSMwD_Q/pub?w=1215&amp;h=874">
[Link to the scheme](https://docs.google.com/drawings/d/10V6rg519NEIGFwVEBf-Jur_q0_TtO5umoI1LoSMwD_Q/pub?w=1215&h=874)