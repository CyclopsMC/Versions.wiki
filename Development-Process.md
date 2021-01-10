This page describes the general development process of Cyclops mods

# Mod structure

In order to reduce code duplication, common code between mods is shared in [CyclopsCore](https://github.com/CyclopsMC/CyclopsCore).
This mod is therefore a dependency for all other mods.

# Issue Management

Issues across all Cyclops repos use the same [issue templates](https://github.com/CyclopsMC/CyclopsCore/tree/master-1.16/.github/ISSUE_TEMPLATE):

* 🐛 Bug report: If something is not working as expected or crashes
* ➕ Feature request: Suggest an idea for this project
* 🐌 Performance issue: An issue with the performance of this mod, such as abnormal lag.
* ❓ Question: A general question
* Other...

Using [GitHub workflows](https://github.com/CyclopsMC/CyclopsCore/tree/master-1.16/.github/workflows), the following automation occurs when issues are created:

* Label new issues: Based on the issue template, the proper issue label is attached (`bug`, `feature-long-term`, `performance`, `question`). Additionally, a label for the relevant Minecraft version is attached.

# Issue labels

# Management of common files

