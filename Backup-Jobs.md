### Created a account username corresponding to the team’s letter which is group-d and added user to the sudo group  

* Successfull login using new credentials

![image](https://github.com/Hayden9993/group-d/assets/64877434/7fbbe8c2-c93a-4762-88d1-7f405f6cf769)

### Arrange home directory with sub-directories

![image](https://github.com/Hayden9993/group-d/assets/64877434/b40f4932-c23d-4802-93bd-a704db0e3d19)

### Generate ssh keys on all vms

```
ssh_keygen
```

### copy ssh public key to remote backup server

```
cat id_rsa.pub | ssh group-d@20.211.153.89 'cat >> ~/.ssh/authorized_keys'
```
