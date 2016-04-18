## Configuração da Máquina de Desenvolvimento:

### Vagrant file:

````
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.box = "onozaty/redmine-3.2"
  
  config.vm.provider "virtualbox" do |vb|
     # Mostrar a GUI da Máquina virtual ao inicializá-la
     #vb.gui = true  
     # Total de Memória alocada
     vb.memory = "1024"
  end
  
  #######  Máquina para desenvolvimento  ########
  config.vm.define :rails do |build_config|
    build_config.vm.hostname = "rails"
	build_config.vm.network :private_network,
	                      :ip => "192.168.33.15"
	#build_config.vm.provision "puppet" do |puppet|
	#  puppet.manifest_file = "servidor.pp"
	#end
	config.vm.provider :virtualbox do |vb|
        vb.customize ["modifyvm", :id, "--memory", "3048"]
    end	
  end
end
````

### Configuração extra para o ambiente de desenvolvimento:

````
yum install geany
yum groupinstall "X Window System"
yum install gnome-classic-session gnome-terminal nautilus-open-terminal control-center liberation-mono-fonts
yum install xclip 
yum install pgadmin3
````
