# Implement mode

Build the screen from the `ready` spec and Figma. Do not run the interview again.

## Inputs

You need the spec (`docs/screens/<slug>.md`) and its Figma link. Use the link in the spec header unless the developer gives another one. Propose the Kotlin screen name and, for XML, the layout name from the spec and the app's naming. Ask only if the spec or the link is missing, or a name is truly unclear.

## Steps

1. **Architecture.** If the app has no `docs/architecture.md`, run the Architecture check in `rules/android_architecture_rules.mdc` and write that file before any feature code. If it exists, follow it.
2. **Read the app.** How it opens screens, and the most similar existing screen. The spec wins over old behavior.
3. **Pick the stack** from the project: View XML, Android Compose, or Compose Multiplatform (KMP / `commonMain`). If unclear, ask once.
4. **Read the rules** from the plugin's top-level `rules/` folder:
   - Always: `android_ui_rules.mdc`, `android_kotlin_rules.mdc`, `android_architecture_rules.mdc`
   - XML: `android_xml_rules.mdc`
   - Compose: `android_compose_rules.mdc`
   - Compose Multiplatform: `android_compose_rules.mdc` and `android_kmp_rules.mdc`
   Do not read stack files you do not use.
5. **Load Figma.** Load the **figma-design-to-code** skill, then `get_design_context` for the node.
6. **Build.** Behavior comes only from the spec: Design notes, Interactions, States, Navigation, Content extremes, Permissions. Do not invent taps or navigation.
7. **Blockers.** If something is unclear and that part cannot be built, ask one question about it the same way the interview asks (shared rule 7). Record the answer in the spec, then keep building.
8. **Check.** Build the module and fix compile errors. If you can run the app, open the screen once.
9. **Finish.** Set Status to `implemented` and update Last updated. Leave unrelated open questions as they are.
