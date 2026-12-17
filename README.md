Simple Keyring In Perl (Skip)
==============================

1. Introduction

    Skip is a lightweight and portable tool for managing secrets such as
    login passwords and automating the programs that use them without
    leaving secrets unencrypted on disk.  Skip works with common CLI
    programs including fetchmail, getmail, msmtp, scp, ssh, and ssh-add
    without requiring program modifications.

    The security profile of Skip is similar to other agent-based
    authentication stores such as ssh-agent and gpg-agent.  When an
    agent is running, processes running under your UID that can access
    the agent's UNIX socket can query secrets from it.  Unlike older
    keyring scripts, Skip v0.20 is hardened specifically for modern
    Linux systems:

        o Vault encryption uses Argon2id key derivation and
          authenticated AES-256-GCM (replacing unauthenticated CBC/MD5
          and Storable deserialization).
        o The agent keeps only the derived 256-bit key in memory (never
          the plaintext master password) and zeroes buffers on exit.
        o The agent socket lives in $XDG_RUNTIME_DIR (tmpfs in RAM,
          0700, automatically cleaned on logout) rather than $HOME.
        o Socket connections are verified on both ends using Linux
          kernel credentials (SO_PEERCRED) to ensure peer UID == $UID.
        o Symlinks, unsafe directory/file permissions, and core dumps /
          ptrace (via RLIMIT_CORE=0 and PR_SET_DUMPABLE=0) are blocked.

    The primary benefit of Skip is protecting secrets at rest and
    preventing unencrypted secrets from hitting backups or cloud syncs.
    Note that unless encrypted swap and hibernation (or zram without
    backing store) are configured, process memory can still be written
    to swap/hibernation images by the kernel.


2. Installation

    Skip requires Perl >= 5.36 and the following CPAN modules:

        Required:
            o Crypt::Argon2
            o CryptX            (Crypt::AuthEnc::GCM, Crypt::PRNG)
            o Expect
            o Term::ReadKey

        Recommended (Linux runtime hardening):
            o BSD::Resource     (disables core dumps via RLIMIT_CORE=0)
            o Linux::Prctl      (disables ptrace via PR_SET_DUMPABLE=0)

    (On Perl 5.32, e.g. RHEL 9, change `use v5.36;` to `use v5.32;
    use strict; use warnings; use feature qw(say state signatures);
    no warnings 'experimental::signatures';`.)

    2.1. Installing dependencies on Linux

        Debian / Ubuntu:
            sudo apt install libcrypt-argon2-perl libcryptx-perl \
                libexpect-perl libterm-readkey-perl \
                libbsd-resource-perl liblinux-prctl-perl

        Fedora / RHEL (with EPEL):
            sudo dnf install perl-Crypt-Argon2 perl-CryptX \
                perl-Expect perl-TermReadKey perl-BSD-Resource

        Via cpanm:
            cpanm Crypt::Argon2 CryptX Expect Term::ReadKey \
                BSD::Resource Linux::Prctl

    2.2. Installing the executable

        Place "skip" somewhere in your $PATH and make it executable:

            install -m 0755 skip /usr/local/bin/skip

    2.3. Default file locations

        Vault database (-d):
            $XDG_DATA_HOME/skip/skip.db
            (defaults to ~/.local/share/skip/skip.db, mode 0600)

        Agent socket (-s):
            $XDG_RUNTIME_DIR/skip/agent.sock
            (typically /run/user/$UID/skip/agent.sock in tmpfs, mode 0600;
            falls back to /tmp/skip-$UID/agent.sock if unset)


3. Usage

    Skip supports both short and long options (defaults in brackets):

        -a, --agent       start agent
        -d, --db FILE     vault database file [$XDG_DATA_HOME/skip/skip.db]
        -e, --expect EXPR run COMMAND and reply to EXPR with secret from -q NAME
        -f, --forward     forward STDIN to COMMAND and send C-d after EXPR match
        -F, --foreground  run agent in foreground (with -a, e.g. for systemd)
        -h, --help        show help
        -i, --insert NAME insert or update secret (prompted) for NAME
        -l, --list        list stored secret names
        -n, --no-newline  do not print trailing newline on -q
        -p, --passwd      change database master password (re-keys vault)
        -q, --query NAME  query stored secret for NAME from running agent
        -r, --remove NAME remove secret for NAME
        -s, --socket FILE unix socket [$XDG_RUNTIME_DIR/skip/agent.sock]
        -t, --timeout SEC abort COMMAND / exit agent after SEC seconds [15 / 0]
        -x, --exit        direct running agent to exit

    Note: Option parsing stops at the first non-option argument so flags
    intended for COMMAND (e.g. `skip -e 'password:' -q box ssh -p 2222 host`)
    are passed directly to COMMAND.

    3.1. Insert, list, and remove secrets

        Insert or update a secret under a chosen name using -i.  On first
        use, Skip prompts you to create and confirm the vault password:

            skip -i email
            Create db password:
            Confirm db password:
            Enter email secret:
            Secret email stored

        List stored secret names (without revealing secret values) using -l:

            skip -l
            Enter db password:
            email

        Remove a secret using -r:

            skip -r email
            Enter db password:
            Secret email removed

    3.2. Change vault master password

        Rotate the vault password and generate a fresh Argon2id salt
        using -p:

            skip -p
            Enter db password:
            Enter new db password:
            Confirm new db password:
            Database password updated (restart running agent if active)

        If an agent is running, restart it (`skip -x && skip -a`) so it
        derives the new key.  Queries against a re-keyed vault from an
        older agent are rejected with `vault_rekeyed_restart_agent`.

    3.3. Start and stop the agent

        Start the background agent using -a:

            skip -a
            Enter db password:
            Agent started

        Skip detects an already-running agent on the same socket, so -a
        is safe to call in shell startup scripts:

            skip -a
            Agent already running

        Stop the running agent (and unlink its socket) using -x:

            skip -x
            Agent killed

        Auto-expire the agent after a given number of seconds with -t:

            skip -a -t 28800    # exit after 8 hours

        Run in the foreground with -F (for systemd user services, etc.):

            skip -a -F

    3.4. Query secrets

        Query a secret from the running agent using -q (no password prompt):

            skip -q email
            yourpassword

        Use -n to suppress the trailing newline (useful in command
        substitutions or pipes that do not strip newlines):

            skip -q -n email

    3.5. Run a command and reply to a prompt

        Provide a match expression (-e), secret name (-q), and command:

            skip -e match_expression -q secret_name command [args...]

        Skip waits up to 15 seconds by default (-t overrides; -t 0 waits
        indefinitely), sends the secret followed by a newline when EXPR
        matches, and hands interactive control back to your terminal,
        propagating the child process's exit code.

        Use -f to forward STDIN to COMMAND and send Ctrl-D after the match.


4. Example Use Cases

    All examples below assume the secret is stored under the name "X".

    4.1. msmtp

        Use "passwordeval" in ~/.config/msmtp/config:

            account X
                passwordeval "skip -q X"
                ...

    4.2. fetchmail / getmail

        skip -e 'Enter password' -q X getmail
        skip -e 'Enter password' -q X fetchmail

    4.3. ssh / scp

        skip -e 'password:' -q X ssh -p 2222 user@host
        skip -e 'password:' -q X scp file user@host:

    4.4. ssh-add

        skip -e 'Enter passphrase' -q X ssh-add

    4.5. systemd --user service

        Save as ~/.config/systemd/user/skip-agent.service:

            [Unit]
            Description=Skip Keyring Agent

            [Service]
            Type=simple
            ExecStart=/usr/local/bin/skip -a -F -s %t/skip/agent.sock
            LimitCORE=0
            NoNewPrivileges=yes

            [Install]
            WantedBy=default.target


5. Security Architecture & Migration

    5.1. Vault format (v2)

        Each database file is a JSON envelope containing:
            o KDF parameters: Argon2id (t_cost=3, m_factor=64M,
              parallelism=1, 16-byte CSPRNG salt)
            o Cipher: AES-256-GCM with a fresh 12-byte CSPRNG IV per write
            o AAD: version, KDF parameters, salt, and IV authenticated
              alongside the ciphertext
            o Encrypted payload: UTF-8 JSON mapping secret names to values

        Vault updates are written to a newly created 0600 temporary file
        (O_CREAT|O_EXCL) and atomically renamed into place.

    5.2. Migrating from Skip v0.1x

        Because v0.20 replaces unauthenticated Crypt::CBC + Storable with
        Argon2id + AES-256-GCM + JSON, legacy ~/.skip.db files are not
        automatically converted.  To migrate:

            1. With the old v0.11 script running its agent, query your
               existing secrets and re-insert them into the v0.20 vault
               with `skip -i <name>`.
            2. Stop the old agent (`skip -x`) and remove ~/.skip.db
               (e.g. `rm -f ~/.skip.db`; note `shred` may not erase old
               blocks on copy-on-write filesystems or SSDs).


Questions, comments, fixes, and/or enhancements welcome.
