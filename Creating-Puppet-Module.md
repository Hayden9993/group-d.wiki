##### *puppet modules are stored at ```/etc/puppetlabs/code/modules``` on the mgmt server*
 
##### *puppet environments are stored at ```/etc/puppetlabs/code/environments``` on the mgmt server*
 
# Puppet module layout 
 
##### *for this example I will use our sudo module which ensures sudo is installed and then sends a premade sudoers file*
 
The module is created in the module directory in a directory matching the module name 
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/e7bfd139-c343-4c48-9513-c7e96c8e5754)
 
inside of this directory should be 3 main sub directories labelled 'files', 'manifests', and 'packages' 
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/b5cf3e3b-b434-44a2-9bf5-b1c21b3cff97)

## Files directory
 
Contains files that can be grabbed by the module manifests and sent to an agent. in the example of our sudo module it holds the sudoers filepath 
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/7e7998a2-dc91-4efd-b7f4-533a0605fc8b)
 
## Manifest directory
 
**contains manifest files that agents read to match the state outlined in the manifests.**
 
The init.pp file is the first manifest that is read by the agent. 

### init.pp file example
 
```
class sudo {
  package { 'sudo':
    ensure => present,
  }

  file { '/etc/sudoers':
    ensure  => file,
    owner   => 'root',
    group   => 'root',
    mode    => '0440',
    source  => 'puppet:///modules/sudo/etc/sudoers',
    require => Package['sudo'],
  }
}
```

**note: The source (when referencing a file in the module file directory) wont include /file in the path. The route puppet:///modules/sudo points to inside of the modules file directory**
 
Other files with the .pp extension can be added to the directory and referenced from the init.pp file like this 
 
```
class exampleClass {
    include exampleClass::install, exampleClass::config, exampleClass::service
}
```
 
Example .pp file
 
**install.pp**
 
```
class exampleClass::install {
  <class content>
}
```
 
## Templates directory
 
---
 
# Calling the module

Inside of the environment manifest site.pp file you can outline which nodes use your modules use using include < module name >
 
*Example site.pp file path:* 
![image](https://github.com/Hayden9993/group-d/assets/125922692/d8497274-258d-4b96-a28d-43cb560a4455)
 
## Example site.pp file
 
```
node 'db-d.foo.org.nz' {
 include sudo
  package { 'vim':
    ensure => present,
  }
}
```
 
In the example above the sudo package will be included for the db-d agent.




 




 

