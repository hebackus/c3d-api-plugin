---
name: c3d-data-shortcuts
description: Data shortcut references, cross-drawing objects, broken reference repair
---

# Civil 3D Data Shortcuts and Cross-Drawing References

Use this skill when working with data shortcuts, creating or managing cross-drawing references, synchronizing imported references, repairing broken references, or configuring data shortcut working and project folders.

## Overview

Data shortcuts allow Civil 3D objects in one drawing (the source) to be referenced read-only into other drawings (the host). The .NET API exposes this through the `DataShortcuts` static class and the `DataShortcutManager` class in `Autodesk.Civil.DataShortcuts`. The assembly is `AeccDataShortcutMgd.dll`.

```
Working Folder
  └── Project Folder (_Shortcuts/ subfolder)
        ├── Alignments.xml
        ├── Surfaces.xml
        ├── Pipe Networks.xml
        ├── Pressure Pipe Networks.xml
        ├── Corridors.xml
        └── View Frame Groups.xml
```

## Assembly Reference (easy to get wrong)

The `DataShortcuts` **class** ships in **`AeccDataShortcutMgd.dll`**, not `AeccDbMgd.dll`.
`AeccDbMgd.dll` carries only the `DataShortcutEntityType` enum and `DataShortcutKey`. A
project that references `AeccDbMgd` alone will resolve the enum and then fail to find the
class, which reads as a confusing "type or namespace does not exist" on an import that
looks correct.

## Supported Reference Types (`DataShortcutEntityType`)

There is no `RefType` enum. The enum is `Autodesk.Civil.DataShortcuts.DataShortcutEntityType`,
and these are its complete values:

```csharp
using Autodesk.Civil.DataShortcuts;

// DataShortcutEntityType
//   Unknown             = 0
//   Alignment           = 1
//   PipeNetwork         = 2
//   PressurePipeNetwork = 3
//   Corridor            = 4
//   Profile             = 5
//   SampleLineGroup     = 6
//   ViewFrameGroup      = 7
//   Surface             = 8
```

Two gotchas worth knowing before you write against this:

- **There is no `Pond` member**, even though Civil 3D creates a `Ponds` folder in the
  `_Shortcuts` catalog. Ponds cannot be brought in with `CreateReference`.
- **The numeric `entityType` stored in `ShortcutsFolders.xml` is a different enumeration.**
  An alignment is `3` on disk but `Alignment = 1` here. Reading the number off the XML and
  casting it compiles cleanly and mis-types every object — key off the `_Shortcuts\<Type>\`
  folder name instead.

## Managing Working and Project Folders

### Get and Set Working Folder

```csharp
using Autodesk.Civil.DataShortcuts;

// Get current working folder path
string workingFolder = DataShortcuts.GetWorkingFolder();
ed.WriteMessage("Working folder: {0}\n", workingFolder);

// Set a new working folder path
DataShortcuts.SetWorkingFolder(@"C:\Civil3D Projects");
```

Changing the working folder rebinds **every** open drawing's notion of the current
project, so prefer to detect a mismatch and tell the user rather than silently repointing
it on their behalf.

### Get and Set Project Folder

```csharp
// Get current project folder
string projectFolder = DataShortcuts.GetCurrentProjectFolder();
ed.WriteMessage("Project folder: {0}\n", projectFolder);

// Set project folder (name of the data folder under the working folder)
DataShortcuts.SetCurrentProjectFolder("MyProject");

// Get the data shortcut project ID for a given path — returns a STRING, not an int
string projectId = DataShortcuts.GetDSProjectId(@"C:\Civil3D Projects\MyProject");

// Associate a data shortcut project with a drawing
DataShortcuts.AssociateDSProject(projectId, doc.Database, isSave: true);
```

### Listing Published Items

```csharp
// The manager takes a bool, not a ref int
using (DataShortcutManager dsMgr = DataShortcuts.CreateDataShortcutManager(true))
{
    int count = dsMgr.GetPublishedItemsCount();
    for (int i = 0; i < count; i++)
    {
        // PublishedItem — there is no "DSEntityInfo" type
        PublishedItem info = dsMgr.GetPublishedItemAt(i);
        ed.WriteMessage("Name: {0}, Type: {1}, Source: {2}, Broken: {3}\n",
            info.Name, info.DSEntityType, info.SourceFileName, info.IsBroken);
    }
}
```

`PublishedItem` exposes **fields** (not properties): `Name`, `DSEntityType`,
`SourceFileName`, `SourceLocation`, `IsBroken`, `Description`.

Note that the published name routinely differs from the source object's name, and
published names are **not unique** — the same name can appear more than once with
different source drawings. Do not treat the name as a key.

## Creating Data References (Importing Shortcuts)

### Using DataShortcuts.CreateReference

Two overloads, both returning `ObjectIdCollection` — the ids of everything the reference
created. That return value is the whole mechanism for styling a DREF: create it, then set
style / layer / label set / parts list on the ids that come back.

```csharp
using Autodesk.Civil.DataShortcuts;
using Autodesk.Civil.ApplicationServices;

ObjectIdCollection created = DataShortcuts.CreateReference(
    doc.Database,               // target database (host drawing)
    @"C:\...\202204401_BP001.dwg", // source drawing path
    "EG Surface",               // entity name in the source drawing
    DataShortcutEntityType.Surface);

// The other overload takes an already-open source Database in place of the path.
```

### Using DataShortcutManager.CreateReference

```csharp
using (DataShortcutManager dsMgr = DataShortcuts.CreateDataShortcutManager(true))
{
    int itemIndex = -1;
    int count = dsMgr.GetPublishedItemsCount();
    for (int i = 0; i < count; i++)
    {
        PublishedItem info = dsMgr.GetPublishedItemAt(i);
        if (info.Name == "Main Road CL" && info.DSEntityType == DataShortcutEntityType.Alignment)
        {
            itemIndex = i;
            break;
        }
    }

    if (itemIndex >= 0)
    {
        ObjectIdCollection created = dsMgr.CreateReference(itemIndex, doc.Database);
        ed.WriteMessage("Reference created for alignment 'Main Road CL'.\n");
    }
}
```

### Batch Import Multiple References

```csharp
using (DataShortcutManager dsMgr = DataShortcuts.CreateDataShortcutManager(true))
{
    DataShortcutEntityType[] typesToImport = {
        DataShortcutEntityType.Surface,
        DataShortcutEntityType.Alignment,
        DataShortcutEntityType.PipeNetwork
    };

    int imported = 0;
    int count = dsMgr.GetPublishedItemsCount();
    for (int i = 0; i < count; i++)
    {
        PublishedItem info = dsMgr.GetPublishedItemAt(i);
        if (Array.IndexOf(typesToImport, info.DSEntityType) < 0)
            continue;

        try
        {
            ObjectIdCollection created = dsMgr.CreateReference(i, doc.Database);
            imported++;
            ed.WriteMessage("Imported: {0} ({1}), {2} object(s)\n",
                info.Name, info.DSEntityType, created.Count);
        }
        catch (System.Exception ex)
        {
            // Isolate per item: one failure must not abandon the rest of the batch.
            ed.WriteMessage("Failed to import {0}: {1}\n", info.Name, ex.Message);
        }
    }

    ed.WriteMessage("Total imported: {0}\n", imported);
}
```

Wrap a batch in one `doc.LockDocument()` and one transaction so it lands as a single undo
step, and keep the per-item `catch` — letting an exception escape the loop skips the
commit and discards every reference the batch already created.

## Identifying Reference Objects

### Checking If an Entity Is a Reference

```csharp
using (Transaction ts = db.TransactionManager.StartTransaction())
{
    Alignment align = ts.GetObject(alignId, OpenMode.ForRead) as Alignment;

    // Check if this entity is a data reference (read-only cross-drawing ref).
    // Note these are METHODS, not properties.
    if (align.IsReferenceObject())
    {
        ed.WriteMessage("'{0}' is a data reference.\n", align.Name);

        // Get reference information
        DataShortcutKey dsKey = align.GetReferenceInfo();
        ed.WriteMessage("  Source drawing: {0}\n", dsKey.SourceDrawing);
        ed.WriteMessage("  Source entity:  {0}\n", dsKey.Name);
        ed.WriteMessage("  Ref type:       {0}\n", dsKey.Type);
        ed.WriteMessage("  Source exists:  {0}\n", dsKey.IsSourceDrawingExistent);
    }

    // Check for sub-objects (e.g., profiles that came along with an alignment ref)
    if (align.IsReferenceSubObject())
    {
        ed.WriteMessage("'{0}' is a reference sub-object.\n", align.Name);
    }

    ts.Commit();
}
```

### Iterating All Reference Entities in a Drawing

```csharp
CivilDocument doc = CivilApplication.ActiveDocument;

using (Transaction ts = db.TransactionManager.StartTransaction())
{
    // Check surfaces
    foreach (ObjectId surfId in doc.GetSurfaceIds())
    {
        var surf = ts.GetObject(surfId, OpenMode.ForRead) as Autodesk.Civil.DatabaseServices.Surface;
        if (surf.IsReferenceObject())
            ed.WriteMessage("DREF Surface: {0}\n", surf.Name);
    }

    // Check alignments
    foreach (ObjectId alignId in doc.GetAlignmentIds())
    {
        var align = ts.GetObject(alignId, OpenMode.ForRead) as Alignment;
        if (align.IsReferenceObject())
            ed.WriteMessage("DREF Alignment: {0}\n", align.Name);
    }

    // Check pipe networks
    foreach (ObjectId netId in doc.GetPipeNetworkIds())
    {
        var network = ts.GetObject(netId, OpenMode.ForRead) as Network;
        if (network.IsReferenceObject())
            ed.WriteMessage("DREF Network: {0}\n", network.Name);
    }

    ts.Commit();
}
```

## Synchronizing References

References auto-synchronize when the host drawing opens. There is **no** `SynchronizeImport`
method on `DataShortcuts` — to force a resynchronize, run the built-in
`AECCFORCESYNCHRONIZEREFERENCES` command.

## Repairing Broken References

References break when the source drawing is moved, renamed, or deleted.

### Detect Broken References

There is no `GetBrokenDRefCount` / `GetBrokenDRefEntityId` on `DataShortcutManager`. Find
broken references from the entities themselves — `GetReferenceInfo()` reports whether the
source drawing is still there:

```csharp
using (Transaction ts = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId alignId in civilDoc.GetAlignmentIds())
    {
        var align = (Alignment)ts.GetObject(alignId, OpenMode.ForRead);
        if (!align.IsReferenceObject())
            continue;

        DataShortcutKey key = align.GetReferenceInfo();
        if (!key.IsSourceDrawingExistent)
            ed.WriteMessage("  Broken: {0} -> {1}\n", align.Name, key.SourceDrawing);
    }

    ts.Commit();
}
```

At the *catalog* level, `PublishedItem.IsBroken` reports the same thing for published items:

```csharp
using (DataShortcutManager dsMgr = DataShortcuts.CreateDataShortcutManager(true))
{
    int count = dsMgr.GetPublishedItemsCount();
    for (int i = 0; i < count; i++)
    {
        PublishedItem info = dsMgr.GetPublishedItemAt(i);
        if (info.IsBroken)
            ed.WriteMessage("  Broken shortcut: {0} -> {1}\n", info.Name, info.SourceFileName);
    }
}
```

### Repair a Broken Data Reference in the Drawing

```csharp
// Two args, not three — point the broken reference at a new source drawing.
bool repaired = DataShortcuts.RepairBrokenDRef(
    brokenEntityId,                          // ObjectId of the broken reference entity
    @"C:\Projects\Source\Design.dwg");       // new target drawing full path
```

### Repair a Broken Data Shortcut in the Project

`RepairBrokenDataShortcut` is an **instance** method on `DataShortcutManager` (it fixes the
project catalog), not a static on `DataShortcuts`:

```csharp
using (DataShortcutManager dsMgr = DataShortcuts.CreateDataShortcutManager(true))
{
    bool repaired = dsMgr.RepairBrokenDataShortcut(/* see overloads */);
    ed.WriteMessage(repaired ? "Data shortcut repaired.\n" : "Repair failed.\n");
}
```

## DataShortcutKey Properties

When you call `entity.GetReferenceInfo()` on a reference entity, the returned `DataShortcutKey` contains:

- Name (string, get) — name of the entity in the source drawing
- SourceDrawing (string, get) — full path to the source drawing file
- Type (DataShortcutEntityType, get) — type of referenced entity
- IsSourceDrawingExistent (bool, get) — whether the source drawing is still at that path
- HandleHigh / HandleLow (uint, get) — the source entity's handle

## DataShortcuts Static Methods

Verified against the 2026 API. Assembly: **`AeccDataShortcutMgd.dll`**.

- GetWorkingFolder() -> string — current working folder path
- SetWorkingFolder(string newVal) — sets the working folder
- GetCurrentProjectFolder() -> string — current project folder
- SetCurrentProjectFolder(string nameNewDataFolder) — sets the current project folder
- GetOtherProjectFolders() -> IList&lt;string&gt;
- GetDSProjectId(string projectPath) -> **string** — project ID (a string, not an int)
- AssociateDSProject(string projectId, Database drawing, bool isSave) — plus two other overloads
- CreateDataShortcutManager(bool isValidCreation) -> DataShortcutManager
- CreateReference(Database hostDrawing, string sourceDrawingFilename, string entityName, DataShortcutEntityType dsEntityType) -> **ObjectIdCollection**
- CreateReference(Database hostDrawing, Database sourceDrawing, string entityName, DataShortcutEntityType dsEntityType) -> ObjectIdCollection
- CreatePartialReferenceSurface(...) -> ObjectId, UpdatePartialReferenceSurface(...)
- RepairBrokenDRef(ObjectId brokenDRefId, string targetDwgFullPath) -> bool — plus one other overload
- CreateProjectFolder(...), GetAllProjectFolders(...), SaveDataShortcutManager() -> bool
- GetAssociateShortcutProjectIdFromDrawing(...) -> string, GetDescriptionDataShorcutProjectFolder(...) -> string

There is **no** `SynchronizeImport` on this class. Use the `AECCFORCESYNCHRONIZEREFERENCES`
command for a full resynchronize.

## DataShortcutManager Instance Methods

- GetPublishedItemsCount() -> int
- GetPublishedItemAt(int index) -> **PublishedItem**
- CreateReference(int index, Database hostDrawing) -> ObjectIdCollection
- IsItemAtIndexAlreadyPublished(...) -> bool
- GetItemNameAt(...) -> string, GetParentItemIndex(...) -> int
- GetDependentItemsIndexList / GetDirectChildrenItemsIndexList / GetRecursiveChildrenItemsIndexList -> IList&lt;int&gt;
- GetCurrentlySelectedItemsIndexList() -> IList&lt;int&gt;, SetSelectItemAtIndex(...) -> bool
- GetExportableItemsCount() -> int, GetExportableItemAt(...) -> ExportableItem
- RepairBrokenDataShortcut(...) -> bool, HasExpired() -> bool, Validate() -> void
- Dispose() — releases unmanaged resources (always call, or use a `using` block)

There is **no** `GetBrokenDRefCount` or `GetBrokenDRefEntityId` on this class.

## Entity Reference Members

These are **methods**, not properties:

- IsReferenceObject() -> bool — the entity is a data reference from another drawing
- IsReferenceSubObject() -> bool — the entity came as a child of a referenced parent
- GetReferenceInfo() -> DataShortcutKey — source drawing and entity info for a reference

## Gotchas

- Data reference entities are **read-only** in the host drawing; opening ForWrite on referenced properties throws an exception
- `DataShortcutManager` holds unmanaged resources; always call `Dispose()` or use a `using` block
- `SetWorkingFolder` and `SetCurrentProjectFolder` do not validate the path; invalid paths cause failures on next shortcut operation. They are also **global** — changing them rebinds every open drawing, so detect a mismatch and report it rather than repointing silently
- Civil 3D's own shortcut XML stores layer/color/linetype overrides but has **no** concept of style, label set, or parts list — apply those yourself to the `ObjectIdCollection` that `CreateReference` returns
- Reference sub-objects (e.g., profiles imported with an alignment) cannot be individually removed; removing the parent reference removes all children
- Creating a reference to an entity that already exists as a DREF in the drawing throws an exception; check `IsReferenceObject` first
- The `_Shortcuts` subfolder is created automatically by Civil 3D in the project folder; do not manually create or modify its XML files
- Use the `AECCFORCESYNCHRONIZEREFERENCES` built-in command to force a resynchronize; there is no `SynchronizeImport` API method despite what older notes claim
- Pressure network references require Civil 3D 2020+ API; earlier versions only support gravity `PipeNetwork`

## Related Skills

- `c3d-root-objects` — CivilDocument, transactions, and collection access patterns used with reference entities
- `c3d-alignments` — Alignment creation and queries; alignment DREFs are the most common reference type
- `c3d-surfaces` — Surface objects that can be published and referenced across drawings
- `c3d-profiles` — Profiles that accompany alignment references as sub-objects
- `c3d-pipe-networks` — Gravity and pressure pipe networks publishable via data shortcuts
