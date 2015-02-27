require 'fog'
gem 'fog-xenserver'

### Finding a VM

Once you establish a connection, you can use this to manipulate VMs (Remember, in Fog, VMs are referred to as "server").  For the examples below, I have replaced variables with static values (notated in ALL CAPS) to make things a little easier.

```ruby
# Define your connection

def self.connection
  conn = Fog::Compute.new({
    :provider           => 'Xenserver',
    :xenserver_url      => 'MY_XENSERVER_URL',
    :xenserver_username => 'MY_XENSERVER_USERNAME',
    :xenserver_password => 'MY_XENSERVER_PASSWORD',
  })
end

# Find your VM using the VM's name

def get_server(vm_name)
  connection.servers.find { |server| server.name == vm_name }
  #This example used server.name.  You can also use other server attributes to search.  UUID is another common one.
end

# Call the new "get_server" method:

get_server('MY_DESIRED_VM_NAME')
```

### Shutting Down a VM

Now that we have found the VM in question, we can shut it down.  In the below example, I will leverage the code to find a VM (above), but will add a new method to cleanly shut down said VM.

```ruby
# Shut down your VM cleanly

def shutdown_server(vm_name)

  # Try to find the server (VM) using the "get_server" method.  If found, shut down said VM cleanly.
  server = get_server(vm_name)

  # Check if the server exists
  if server.nil?
    info("Server #{vm_name} does not exist.")
    return

  # Check if the server is running.
  elsif !server.running?
    info ("Server #{vm_name} is not currently running.")
    return

  # Shut down the server.
  else
    server.clean_shutdown
    info("Server #{vm_name} has been shut down cleanly.")
  end
end

# Call the new "shutdown_server" method:

shutdown_server('MY_DESIRED_VM_NAME')

```

### Destroying a VM

You can use the same procedure to destroy a VM.  In the below example, I will leverage the code to find and shutdown a VM (above), but will add a new method to destroy said VM.

```ruby
def destroy(vm_name)
  server = get_server(vm_name)
  if server.nil?
    info("Server #{vm_name} does not exist.")
    return
  else
    if server.running?
      shutdown_server(vm_name)
    end
    server.destroy
    info("Server #{vm_name} has been destroyed.")
  end
end

# Call the new "destroy" method:

destroy('MY_DESIRED_VM_NAME')
```
