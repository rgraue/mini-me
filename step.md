# llama config

export OLLAMA_HOST=0.0.0.0
export OLLAMA_ORIGINS="*"
export OLLAMA_MODELS=~/development/models

# windows stuff 

-- get wsl ip
wsl hostname -I 

netsh interface portproxy add v4tov4 listenport=11434 listenaddress=0.0.0.0 connectport=11434 connectaddress=172.19.106.37

-- to view 
netsh interface portproxy show all

there is an ollama firewall outbound rule btw.
