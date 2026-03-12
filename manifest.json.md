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

# TIMBERBORN VERSION FORMAT STRUCTURE

[Numeric] - [Meta (Optional)] - [Branch (Optional)]

1. NUMERIC PART (REQUIRED)
   - Format: "x.y.z.w" (dot-separated integers)
   - Logic: Split by '.' and parsed into an array of integers for comparison.
   - Development Version: A numeric value of "0" indicates a dev build.

2. BRANCH IDENTIFIER (OPTIONAL)
   - Character: 'x' (lowercase) denotes an Experimental branch.
   - Detection: Detected if the string is split by '-' and the 3rd segment starts with 'x'.

3. COMPATIBILITY/META SEGMENTS (OPTIONAL)
   - Format: Strings following the first hyphen.
   - Extraction: The game extracts the version number by taking everything before the first hyphen.

EXAMPLES FOUND IN LOGIC:
- "0.6.0"         -> Numeric: 0.6.0 | Experimental: false
- "0.5.1-6bc2-x"  -> Numeric: 0.5.1 | Experimental: true
- "v1.0.0"        -> Old Format: Handled specifically, defaults to "0.0.0.0"

COMPARISON RULES:
- DEPTH: Comparisons can be limited to specific segments (e.g., major.minor only).
- HIERARCHY: Checked segment by segment (index 0 > index 1, etc.).
- BRANCH: Versions are checked if they originate from the same branch (Experimental vs Main).
```