## Requesting temporary admin access

If you require administrative rights to our systems, please [open an issue](https://github.com/AdoptOpenJDK/openjdk-build/issues/new) stating why, and if your request is approved an owner will grant you time-limited access.

To process your request we'll need a copy of the public SSH key for the identity you will be using to login, please make it reasonably strong, e.g. RSA/2048 or better.  If you need help creating such a key ... you probably don't have the skills required to be granted admin access to the project's machines!

If your request is accepted we will sign your public key, and return the certificate to you as `<yourkey>-cert.pub`.  This is public information, and the certificate won't work without the corresponding private key.
Copy the certificate we send you into your `.ssh` directory, and you can now use that identity to ssh into the machine as user `admin`, then use your sudo rights with care.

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

We have a Certificate Authority (CA) created as  
    `$ ssh-keygen -b 4096 -C "AdoptOpenJDK CA" -f adoptopenjdk_ca`

Our CA's public key is kept in the `openjdk-build/admin/access` [directory](https://github.com/AdoptOpenJDK/openjdk-build/tree/master/admin/access).  The corresponding private key is maintained by the owners and is not shared.  The CA key pair is rotated on a regular basis.

There is also an administrator's account on our machines called `admin` that has sudoers privileges.  This is set-up by `root` as follows:
1. Copy the CA's public key (described above) into `/etc/ssh/adoptopenjdk_ca.pub`
1. Create the functional account `# adduser admin`
1. Use `# visudo -f /etc/sudoers.d/adoptopenjdk` to create a new file containing `admin ALL=(ALL) NOPASSWD:ALL`
1. Disable password logins via ssh, and trust our signed keys using `/etc/ssh/sshd_config` to ensure   
  `PasswordAuthentication no` and   
   `TrustedUserCAKeys /etc/ssh/adoptopenjdk_ca.pub`
1. Restart sshd



