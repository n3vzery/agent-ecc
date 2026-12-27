---
name: verify-shipped-artifact
description: Verify the shipped artifact itself: version, commit, asset link, entry point, and the platform the user runs.
---


# Verify the shipped artifact

Green CI is not a shipped product. Verify the artifact the user will actually run, through the entry point they will actually use.

## Pin the artifact to the fix

- Record the exact version, tag, commit, and asset you are handing over before calling a fix delivered.
- Check that the fix commit is contained in the shipped tag or release commit, not only present on a development branch. Say plainly when a fix is development only and the shipped release still lacks it.
- Fetch the asset link itself and confirm the downloaded or listed asset matches the recorded version and size or hash where one is available. Correct files can still ship behind broken links.
- Put the release in the plan from the start for anything the user or other people will run, including the target platform build and its asset beside the repository and CI steps.

## Check the text bundled with the artifact

- Read the README, listing text, and install instructions inside the package against the channel and version being published, and fix any claim the publication itself makes false.
- Search the bundled text for stale state words about availability, installation, and version before the version bump is cut.
- When files move or rename, resolve every relative reference from its new location before handover, including markdown links, image sources, and anchors, and state how many references were checked and how many were broken.

## Exercise the entry point the user uses

- Test the path the user will really take: the shortcut, launcher, updater, installer, extension picker, or first launch, not only the built binary or library.
- Check that any self-repair code can run when the entry point itself is broken, and ship an external repair or a one-step workaround when it cannot.
- Cover the upgrade path from the broken state as well as a fresh install.
- Run the artifact against a real-shaped input from the user where one is available. Synthetic tests passing is necessary, not sufficient.
- Screenshot every changed surface of the shipped build before release and inspect the render itself. An inline icon with no size constraint can render at full panel size while the source reads correctly.

## Build for the platform the user runs

- Name the target operating system, architecture, and processor floor in the brief before building. A binary for another platform is a proof of concept, not the deliverable.
- Put a missing target platform build in the first line of the report, with the route that will produce it or the exact step that needs the user word.
- Verify the delivered executable format before handover: subsystem, imports, size, and whether a console window will open beside the interface. Name the real machine run that remains untested.

## Verify against the real host

- Name the actual host application and version the user runs before shipping an extension or plugin. Do not assume a fork behaves like the upstream host it resembles.
- Check host restrictions and manifest declarations that can hide or disable the artifact in the real host, such as restricted modes for editor extensions.
- Trace every gate between an explicit setting switch and the rendered effect. Ship so an explicit on either produces the effect or the interface says why it cannot, and never leave a silent no-op behind a switch the user turned on purpose.

## Prove a self-update loop end to end

- Treat a shipped self-update fix as unproven until one real update lands on the user machine, the process restarts itself, and a health check answers on the new version, through the same transport the work depends on.
- Never tell the user the loop is fixed or that they can sleep on it while the only proof is a green build and a swapped binary.
- Put the user one required manual step first in the report when an update cannot apply itself, and repeat it until the user confirms it.

## Report what was verified

- Verify an action claimed as done against its current state before announcing it.
- Report the shipped version, the commit it contains, the asset checked, and the entry point exercised, with exact run or release identifiers where they exist.
- Separate what you verified yourself from what remains untested in the real environment, so the user is never the first test of a claim you made.
- Check the upstream latest version in the same run before calling an installed copy current, and lead with the gap when it is behind.
