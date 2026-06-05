# PaperTrail To-Do Notebook — Person 2 Submission

## Run the project

Open `PaperTrailTasks.slnx` in Visual Studio with .NET 10 installed, then run the `PaperTrailTasks` project.

Terminal command:

```bash
dotnet run --project PaperTrailTasks/PaperTrailTasks.csproj
```

## Assignment requirements included

- The input field uses two-way data binding: `@bind="taskToAdd"`.
- Tasks are shown dynamically in the checklist using one-way Razor display: `@item`.
- The **Clear All** button calls `RemoveEverything()` and clears the list.
- The component is interactive through Blazor Interactive Server rendering.

## Main component

The assignment component is located at:

`PaperTrailTasks/Components/ChecklistPanel.razor`
