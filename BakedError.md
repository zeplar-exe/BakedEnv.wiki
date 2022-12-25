# Baked Error

All parser/interpreter errors take the form of `BakedError`.

## JSON Definitions

Every builtin error is defined in `SourceGeneration/ErrorSourceGen/Resources/`, in various JSON files (any amount is allowed, even in subdirectories). There is a usable JSON schema available for use as well. The overall format, though, is the following;

```json
{
    "error_id": {
        "name": "MyError",
        "short": "Something went wrong! Type '{type}' does not exist!"
        "long": "An internal error occurred which cannot be immediately backtracked. Please report this incident to [our help desk](https://example.com/) with steps to reproduce this error."
    }
}
```

> Note that numeric_error_id is not required to be a number, but is heavily recommended to be.

In the case that you need to include parameters, simply use curly brackets like so:

`"short": "Type '{type}' does not exist!"`

## Source Generation

This will generate a method among the following lines;

```cs
public partial record struct BakedError(string Id, string Name, string ShortDescription, string LongDescription, ulong SourceIndex)
{
    public static BakedError EMyError(object? type, ulong sourceIndex){
        return new BakedError("error_id", "MyError", string.Format("Something went wrong! Type '{type}' does not exist!", type), "An internal error occurred which cannot be immediately backtracked. Please report this incident to [our help desk](https://example.com/) with steps to reproduce this error.", sourceIndex);
    }
}
```

As this is a source generator, a rebuild must take place before your new errors are added.