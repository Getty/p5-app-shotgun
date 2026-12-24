# App::Shotgun

Mass upload of files over FTP or SFTP: every file of a file list reaches every target on every run.

## Description

`App::Shotgun` sends a list of files to one or more targets. Nothing is compared
- no size, no timestamp, no checksum - every file goes to every target, every
time. That is the name and the promise.

Files go up file after file and target after target: the first file reaches all
targets, then the next file follows. With `parallel` all targets receive the
same file at the same time. Missing directories on a target are created as
needed. The first error stops the run, shuts all targets down and leaves
`success` false and `error` set.

File names are relative to `source` and to the path of the target: a name that
is absolute or has a `..` part (a backslash counts as a separator) is refused
before anything is connected, and so are control characters (line ends among
them) in names and target paths. With `filerecursive` symlinks inside `source`
are followed, also inside a linked directory, and loops are left out; a
directory link followed more than 1000 times stops the run, as does a symlink
leading out of `source` (or not resolvable).

Two transports exist: `FTP` and `SFTP`. A target without a `username` takes its
login from `~/.netrc`. SFTP runs with `StrictHostKeyChecking=yes` unless
`ssh_options` say otherwise. Both give up on a server that stays silent for 120
seconds; the FTP target has a `timeout` attribute for that.

## Platforms

App::Shotgun runs on Unix-like systems (Linux, the BSDs, macOS and Cygwin).
Native Windows is not supported: `Expect`, which the SFTP transport depends on,
needs `IO::Tty`, and that does not build there. `Makefile.PL` says "OS
unsupported" and exits there, so CPAN testers grade it NA.

## Installation

```bash
cpanm App::Shotgun
```

## Usage

### From Perl

```perl
use App::Shotgun;

my $shotgun = App::Shotgun->new(
    source => '/path/to/site',
    files  => [ 'robots.txt', 'dir/file.txt', 'index.html' ],
    targets => [
        {
            type     => 'FTP',
            name     => 'Target 1',      # optional
            path     => 'htdocs/',       # optional
            hostname => 'my.local',
            username => 'user',
            password => 'secret',
        },
        {
            type     => 'SFTP',
            name     => 'Target 2',
            path     => '/tmp/testenv',
            hostname => 'myother.local',
            username => 'user',          # key authentication
        },
    ],
);

$shotgun->shot;

print "Success: ", ( $shotgun->success ? 'YES' : 'NO' ), "\n";
print "Error: ", $shotgun->error if !$shotgun->success;
```

The file list comes from `files` / `file`, from a text file with one path per
line (`filelist`), or from the `source` directory (`filerecursive`). Embedded
in a POE-based program, call `shot_poe` instead of `shot` and run the POE
kernel yourself.

### From the command line

```bash
shotgun --filelist a_filelist.txt \
    --target FTP:hostname=localhost:username=testftp:password=test

shotgun --source /path/to/site --file first_file.txt --file second_file.txt \
    --target FTP:hostname=localhost:username=testftp:password=test \
    --target SFTP:hostname=remote.server.com:username=testftp:path=/srv/www
```

Targets are written `type:key=value:key=value...`; a colon cannot be part of a
value. Refused without showing the value: a value other than `password` that
contains `password=`, a hostname with a space, `=`, `;` or a control character,
and a username or password with a control character. Further options: `--source`, `--filerecursive`, `--parallel` and
`--transferlog` (one line per successful transfer). `shotgun` exits with 0 when
every file reached every target and with a code above 0 when the run failed;
the first error is printed. A recursive file list is read in name order.

### Target attributes

| Attribute | FTP | SFTP |
|---|---|---|
| `name`, `hostname`, `path` | yes | yes |
| `port` | yes | yes |
| `username`, `password` | yes | yes |
| `usetls` | yes | - |
| `timeout` | yes | - |
| `ssh_options` | - | yes |

A new transport composes the `App::Shotgun::Target` role.

### Example

`ex/sync.pl` uploads a few files to several FTP and SFTP targets, with the
login taken from `~/.netrc`.

## Modules

- `App::Shotgun` - the class: file list, target list, the upload loop
- `App::Shotgun::Target` - the role every transport composes
- `App::Shotgun::Target::FTP`, `App::Shotgun::Target::SFTP` - the transports
- `shotgun` - the command line

Each carries its full documentation as POD.

## Development

```bash
prove -lr t/
dzil build
```

## Author

Torsten Raudssus <getty@cpan.org>, Apocalypse <APOCAL@cpan.org>

## License

This software is copyright (c) 2026 by Torsten Raudssus <torsten@raudssus.de>.

This is free software; you can redistribute it and/or modify it under the same terms as the Perl 5 programming language system itself.
