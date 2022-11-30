In the `src` folder of the project folder, there are two folders named `main` and `test`.
As the name suggests, `main` folder contains all source code files and `test` folder contains test codes using `JUnit`.

Under the `main` folder, our first packaging layer divides the project into different features (e.g., `AccountCreation`, `chat`, `matching`, etc.).
Under each folder for a feature, the package is once again branched based on Clean Architecture - `control` containing controllers and input models; `presenter` containing presenters, output boundaries, and output models; `entities` containing entities; `useCases` containing interactors and input boundaries. In this way, we could easily follow the structure of clean architecture.

We have also separated a folder for Database with the name of `data.persistency`.