# iOS: Onboarding identity check

Here is a iOS project in Swift that handles this case. Matches a new hire to the ID they uploaded during onboarding.

HR runs the check once, during the first week, and files the result.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Notes

The engine calls are slow enough that they should never run on the main queue.

Not production code. Review the thresholds before you ship anything.
