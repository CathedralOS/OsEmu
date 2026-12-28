# Working on OsEmu

Use Omega for all code, including utilities, fixtures and automation.
Keep reusable processors in Silicon. OsEmu owns PC wiring, devices and
host applications. Keep machine state independent of host services and
drive time and external events explicitly. Report unknown instructions,
unavailable devices and resource limits as inspectable exits.

Use `omega source format` on changed Omega files and `omega build --compare-tests`
on the affected packages. Check guest-visible behavior and refusal paths.
Record what actually ran and distinguish direct entry, synthetic firmware
and cold firmware boots. Keep guest images and generated output out of Git.
