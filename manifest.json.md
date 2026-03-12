```
# TIMBERBORN MANIFEST.JSON OBJECT STRUCTURE

{
  "Id": "string",                   // REQUIRED: Unique mod identifier
  "Name": "string",                 // REQUIRED: Display name
  "Version": "string",              // REQUIRED: Mod version (e.g., "1.0.0")
  "MinimumGameVersion": "string",   // REQUIRED: Minimum Timberborn version
  
  "Description": "string",          // OPTIONAL: Defaults to empty string
  
  "RequiredMods": [                 // OPTIONAL: Array of dependency objects
    {
      "Id": "string",               // REQUIRED: ID of the dependency
      "MinimumVersion": "string"    // OPTIONAL: Defaults to "0"
    }
  ],
  
  "OptionalMods": [                 // OPTIONAL: Array of soft-dependency objects
    {
      "Id": "string",               // REQUIRED: ID of the optional mod
      "MinimumVersion": "string"    // OPTIONAL: Defaults to "0"
    }
  ]
}

# LOGIC NOTES FROM SOURCE:
- The "Id" is strictly validated; if null or whitespace, the mod fails to load.
- "RequiredMods" and "OptionalMods" are both parsed using the same VersionedMod logic.
- All version strings (Version, MinimumGameVersion, MinimumVersion) are converted into 
  Version objects by the Timberborn.Versioning system.
```