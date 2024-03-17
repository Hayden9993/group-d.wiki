# Create a new aliases file on mgmt server
```
sudo vim ~/.bash_aliases
```
# Add in your aliases, example is aliases for the puppet agent commands
```
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-d --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'
```
# Apply those changes to use the aliases
```
source ~/.bashrc
```

 