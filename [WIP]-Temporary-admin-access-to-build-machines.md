## Requesting temporary admin access

If you require administrative rights to our systems, please [open an issue](https://github.com/AdoptOpenJDK/openjdk-build/issues/new) stating why, and if your request is approved an owner will grant you time-restricted access.

To process your request we'll need a copy of the public SSH key you will be using to login, please make it reasonably strong, e.g. RSA/2048 or better.  If you need help creating such a key ... you probably don't have the skills required to be granted admin access to the project's machines!

Once we have returned your signed key you can use that identity to ssh into the machine as user `admin`, then use your sudo rights with care.

### Granting temporary access to a user

Owners can follow the following recipe to grant temporary admin access to a user.
1. The user sends an owner their public key.
1. The owner runs  
    `$ ssh-keygen -s adoptopenjdk_ca -I <githubid> -n admin -z <pr_number> -V <duration> <users_key>.pub`  
where:  
`<githubid>` is the user's Github ID, e.g. `-I tellison`  
`<pr_number>` is the unique PR serial number for this signing request, e.g. `-z 51`  
`<duration>` is the length of time, e.g. `+1d` or `+1w` etc.  
`<users_key>.pub` is the user's public ssh key
1. Return the `<users_key>-cert.pub` to the user.  The user can ssh to the machine with this signed public key for the duration specified by the owner.

When the signed key is used, the github username and request serial number is used to identify the access in server logs.  If necessary, certificates can be revoked before their natural expiry date.

## Implementation

There is a functional account on our machines called `admin` that has sudoers privileges, but cannot login by password.  This is set-up as follows:
1. `# adduser admin`
1. use `# visudo` to add 'admin ALL=(ALL) ALL' to /etc/sudoers
1. Disable password logins via ssh using `/etc/ssh/sshd-config` to specify   
  `PasswordAuthentication no`
1. `# restart ssh`

We also have a Certificate Authority (CA) created as  
    `$ ssh-keygen -b 4096 -C "AdoptOpenJDK CA" -f adoptopenjdk_ca`

Our CA's public key is kept in the `openjdk-build/admin/access` [directory](https://github.com/AdoptOpenJDK/openjdk-build/tree/master/admin/access),
and our SSH servers are configured to trust it with this single line addition to `/etc/ssh/sshd_config`
> TrustedUserCAKeys /etc/ssh/adoptopenjdk_ca.pub

The private key is maintained by the owners and is not shared.  The CA key pair is rotated on a regular basis.
