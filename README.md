# Customize the Edit Dialog Using Templates in Blazor TreeGrid

## Overview

This sample demonstrates how to customize dialog editing in the Syncfusion [Blazor TreeGrid](https://www.syncfusion.com/blazor-components/blazor-tree-grid) component using edit templates. Instead of relying on the default edit dialog layout, the implementation provides a customized dialog interface that allows developers to control the editors, layout, and user experience presented during add and edit operations. This approach is useful when additional validation, custom input controls, or business-specific editing workflows are required for hierarchical data maintained through the TreeGrid.

**Documentation**: https://help.syncfusion.com/grid-sdk/blazor/tree-grid/editing/template-editing

**Online examples**:https://blazor.syncfusion.com/demos/tree-grid/dialog-editing?theme=fluent2

## Features

- Demonstrates TreeGrid dialog editing customization using edit templates.
- Configures TreeGrid editing in Dialog mode for record management.
- Replaces the default TreeGrid edit dialog UI with a customized template.
- Uses custom editor controls rendered inside the dialog template.
- Supports add, edit, update, and delete operations through dialog-based editing workflows.
- Demonstrates editing hierarchical records within the TreeGrid component.
- Shows how custom input elements can be integrated into the dialog template.
- Implements template-driven dialog customization rather than relying on the default generated editors.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizeEditDialog.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizeEditDialog.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation for dialog template editing: https://help.syncfusion.com/grid-sdk/blazor/tree-grid/editing/template-editing

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
