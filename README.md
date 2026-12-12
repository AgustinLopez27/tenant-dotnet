# tenant move-in check for Windows .NET

A small Windows .NET project (C#) for this. Matches the tenant at move-in to their application.

The agent takes a selfie at handover and compares it with the photo from the application.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Build and run

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

Keep the engine files next to the built executable, or the service can't find them.

## See also

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Rough edges are mine; let me know and I'll patch them.
