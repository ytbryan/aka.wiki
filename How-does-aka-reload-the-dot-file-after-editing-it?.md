For bash shell, aka uses the old method of sending a signal and trapping it. 

    def reload_dot_file
      if isOhMyZsh == true
        system("exec zsh")
      else
        system("kill -SIGUSR1 #{Process.ppid}")
      end
    end

The trapping code can be found in the autosource file. When the dot file receives the signal, it will reload itself. 

For zsh shell, it supports auto reloading and aka simply call the shell using `exec zsh`. 