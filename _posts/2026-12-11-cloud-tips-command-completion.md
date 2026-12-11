---
layout: single
title:  "4 Tips to Supercharge Your Terminal by Enabling Tab completion"
author: Dr. Sisay Adugna Chala
date: 2026-12-11
permalink: /posts/2026/12/tips-tab-completion/
excerpt: "Want to enhance your productivity when typing commands on the terminal? This article describes 4 tips on bash autocompletion that allows you to press the `TAB` key while typing a command to automatically complete commands, options, resource names, and other suggestions."
description: "4 Tips to to enhance your productivity when typing commands on the terminal. This article describes bash autocompletion that allows you to press the `TAB` key while typing a command to automatically complete commands, options, resource names, and other suggestions."
header:
  teaser: /images/DevOps-Teaser.jpg
categories: 
  - Cloud
  - DevOps
tags:
  - kubernetes
  - docker
  - minikube
  - DevOps
  - bash
---

Today, I am going to make your terminal a little smarter and your daily development workflow much easier.

If you've ever typed a long Kubernetes command, forgotten an option, or struggled to remember a Docker subcommand, you'll probably love what we're about to configure.

My personal favorite terminal feature is Tab autocompletion. Once you get used to it, typing commands without it feels surprisingly painful! 😄

## What is Bash autocompletion?

Bash autocompletion allows you to press the `TAB` key while typing a command to automatically complete commands, options, resource names, and other suggestions.

For example, instead of typing:

```bash
kubectl get pods
```

You can type:

```bash
kubectl get po<TAB>
```

And Bash can complete `po` to `pods` when the match is unambiguous. When the match is ambiguous, it will shows you all possible options that start with `po` so that you choose the one you wanted.

## 1. Enable kubectl autocompletion

```bash
source <(kubectl completion bash)
```

What does this command do?

- `kubectl completion bash`: Generates the Bash completion script for kubectl.
- `<(...)`: Uses Bash process substitution to provide the generated script as a temporary input.
- `source`: Loads and executes that script in your current shell.

In other words, you're teaching Bash how to autocomplete Kubernetes commands.

If you have a system where you could run kubectl, let's try it!

Type:

```bash
kubectl get <TAB><TAB>
```

You should see suggestions such as:

- pods
- services
- deployments
- namespaces
- nodes

Pretty cool, right?

![Look at kubectl tab completion in action](/images/kubectl-tab-completion.gif)

## 2. Enable Minikube autocompletion

```bash
source <(minikube completion bash)
```

Minikube is a tool that lets you run a local Kubernetes cluster.

This command works similarly to kubectl autocompletion:

- `minikube completion bash` generates completion instructions.
- `source` loads those instructions into your current Bash session.

Let's try it!

Type:

```bash
minikube <TAB><TAB>
```

You should see available Minikube commands, such as:

- start
- stop
- status
- delete
- dashboard
- addons

No more guessing which Minikube command you need!

## 3. Enable Docker autocompletion

```bash
source <(docker completion bash)
```

Docker also provides Bash completion, helping you discover Docker commands and options.

For example, type:

```bash
docker <TAB><TAB>
```

You should see available commands such as:

- run
- build
- ps
- images
- pull
- push
- exec

You can also try:

```bash
docker container <TAB><TAB>
```

This helps you discover available container-related commands.

![Look at docker tab completion in action](/images/docker-tab-completion.gif)

## 4. Make autocompletion permanent

There is one important detail I don't want you to miss!

The three commands above enable autocompletion only in your current terminal session. When you close the terminal, the configuration is lost.

To make it permanent, add the following lines to your `~/.bashrc`:

```bash
# Kubernetes autocompletion
source <(kubectl completion bash)

# Minikube autocompletion
source <(minikube completion bash)

# Docker autocompletion
source <(docker completion bash)
```

Reload your configuration:

```bash
source ~/.bashrc
```

Now autocompletion should be available every time you open a new Bash session.

## Let's practice!

Try these commands yourself:

| Command | What to try |
| --- | --- |
| `kubectl get <TAB>` | Discover Kubernetes resources |
| `kubectl describe <TAB>` | Discover resource types |
| `minikube <TAB>` | Discover Minikube commands |
| `docker <TAB>` | Discover Docker commands |
| `docker container <TAB>` | Discover container operations |

## Recap

You have learned the three commands that enable tab completion:
- source <(kubectl completion bash)
- source <(minikube completion bash)
- source <(docker completion bash)

These three commands might look simple, but they make a real difference when working with Kubernetes, Minikube, and Docker.

I suggest you get into the habit of pressing TAB before manually typing long commands. It saves time, reduces typing mistakes, and makes exploring unfamiliar CLI tools much more enjoyable. Aaand it is the best way to learn the commands.

Happy coding, and may your terminal always autocomplete! 😄

---

Now that you have read the article till the end, did you find this blog post useful? Follow me on [LinkedIn](www.linkedin.com/in/sisayie) for more useful tips and drop me your comment.