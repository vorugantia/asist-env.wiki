## Overview

Shiva is a (soon to be) open-source deep RL learning pipeline that offers various modular algorithms as well as analytics tools (i.e. Tensorboard) for your custom RL environment. The RL environment should be [Gym-like](https://medium.com/@apoddar573/making-your-own-custom-environment-in-gym-c3b65ff8cdaa), i.e. it should follow the same structural conventions as [Open AI Gym](https://gym.openai.com/) environments. We have organized our project space accordingly to be able to run experiments using the Shiva interface.

This tutorial briefly explains how to set up Shiva experiments for our RL environment. In summation, we will [make a custom .ini config file](https://github.com/nflux/Control-Tasks/tree/master/shiva/configs) for our RL environment. For any more information, please refer to the [Shiva project documentation](https://github.com/nflux/Control-Tasks).

#### NOTE: As of 2020, MADDPG is the only algorithm in Shiva that can work with a custom Gym environment, but DQN and PPO should be coming very soon. Please refer to the ICT branch of the Shiva project repo for updates. This tutorial has been written in context of the MADDPG algo.

## Requirements

Shiva requires Python 3.7 and either Ubuntu 16.04 or Mac OS (as of August 2020)

## Installations

First clone their repo:
```
# SSH
git clone git@github.com:nflux/Control-Tasks.git
# HTTP
git clone https://github.com/nflux/Control-Tasks/
```

Then install their requirements and some additional packages via pip:
```
bash ./Control-Tasks/setup/install.sh
pip install mpi4py
```

mpi4py can also be obtained from Open MPI via Homebrew installation:
```
brew install open-mpi
```

## Setup

We have already set up `environment.py` as a Gym-like environment. The first step is to pip install this project onto your local machine. Navigate to our base project directory and run:

```
pip install -e .
```

Now we are able to import and use our project within the Shiva project space. Navigate to Shiva's base project directory `Control-Tasks` and call
```
git checkout origin ICT
```
(For now, this is the particular branch of their project that we want to use.)

We are now ready to make our own configuration file within Shiva. Firstly, add the following import to the top of `Control-Tasks/shiva/shiva/envs/GymEnvironment.py`:
```
import AsistEnv
```

Now, we will create two .ini files in `Control-Tasks/shiva/configs`. These config files contain the hyperparameters and other options for running RL experiments using a particular algorithm. Here are two example config files needed to run the MADDPG algorithm on our environment. 
(MADDPG is the only algorithm on Shiva that works with a custom environment as of August 2020, but single agent algorithms like PPO or DQN are coming soon. Go to `Control-Tasks/shiva/configs/<algorithm name>`, copy one of the preexisting config files (i.e. `Gym-Cartpole.ini`) and rename it to `Gym-Asist.ini`, and then adjust the hyperparameters accordingly.)

`./MADDPG/Agent-Asist.ini`:
```
[Learner]
episodes = 10000
evaluate = False
load_agents = False
save_checkpoint_episodes = 50
episodes_to_update = 1
n_traj_pulls = 5

evolve = False
initial_evolution_episodes = 25
evolution_episodes = 125
p_value = 0.05
perturb_factor = [0.8, 1.2]
eval_path = 'pbt_agents/'

[Algorithm]
type = "MADDPGAlgorithm"
method = "permutations"
update_iterations = 1
loss_function = 'MSELoss'
gamma = 0.98
tau = 0.01

[Buffer]
type = 'MultiTensorBuffer.MultiAgentTensorBuffer'
capacity = 10000
batch_size = 64

[Agent]
lr_range = False
lr_factors = [1000, 10000]
lr_uniform = [1, 10]
epsilon_range = [0, 0.5]
ou_range = [0, 0.5]

optimizer_function = 'Adam'
actor_learning_rate = 0.0001
critic_learning_rate = 0.0001
exploration_steps = 1000

actions_range = [0, 1] ; <- According to our action space definition as of August, 2020
epsilon_start = 0.95
epsilon_end = 0.01
epsilon_episodes = 100
epsilon_decay_degree = 2

noise_start = 0.95
noise_end = 0.1
noise_episodes = 100
noise_decay_degree = 2

[Network]
actor = {'layers': [128, 256, 128], 'activation_function': ['ReLU', 'ReLU', 'ReLU'], 'output_function': None, 'last_layer': True}
critic = {'layers': [128, 256, 128], 'activation_function': ['ReLU', 'ReLU', 'ReLU'], 'output_function': None, 'last_layer': True}
```
The two config lines for `[Network]` assure that we are running a NN with 3 hidden layers (128, 256, 128).

`./MADDPG/Gym-Asist.ini`:
```
[MetaLearner]
type='MPIPBTMetaLearner'
pbt = False
num_mevals = 1
learners_map = {'configs/MADDPG/Agent-Asist.ini': ['AsistEnv-v0']} ; <- IMPORTANT
num_learners_maps = 1
num_menvs_per_learner_map = 1

[Evaluation]
device = "cpu"
;eval_events = ['Average_Reward']
;sort_ascending = [False, True, True, False, True]
;eval_weights = [0.05, 0.1, 0.1, 0.2, 0.2, 0.35 ]
expert_population = 0.2
num_evals = 1
num_envs = 1
;num_agents = 3
;agents_per_env = 1
eval_episodes = 1
eval_path = 'pbt_agents/'

[Environment]
device='gpu'
type='GymEnvironment'
env_name='AsistEnv-v0' ; <- IMPORTANT
action_space = 'discrete'
episode_max_length = 200
num_envs = 1
render = False
port = 5010
normalize = False
reward_factor = 0.1
min_reward = 0
max_reward = 1
episodic_load_rate=1
expert_reward_range= { 'AsistEnv-v0' : [2000,2400] } ; <- IMPORTANT

[Admin]
iohandler_address   = 'localhost:50001'
print_debug         = True
save                = True
traceback           = True
directory           = {'runs': '/runs/Gym-AsistEnv/'} ; <- IMPORTANT
profiler            = True
time_sleep = {'MetaLearner':    0,
             'MultiEnv':        0.01,
             'EvalWrapper':     1,
             'Evaluation':      0.1}
; verbose levels for logs and terminal output
;   0 deactivated
;   1 debug
;   2 info
;   3 details
log_verbosity = {
    'Admin':        0,
    'IOHandler':    1,
    'MetaLearner':  1,
    'Learner':      2,
    'Agent':        0,
    'Algorithm':    2,
    'MultiEnv':     1,
    'Env':          1,
    'EvalWrapper':  1,
    'Evaluation':   1,
    'EvalEnv':      0
    }
```

Finally, to run the algorithm on our environment (MADDPG algorithm in this case), call the following line in `Control-Tasks/shiva`:
```
python shiva -c MADDPG/Gym-Asist.ini
```

## Config issues

(As of August 2020) Might have to manually change the following lines:

`Control-Tasks/shiva/shiva/algorithms/MADDPGAlgorithm.py`:
```
# Change line 43 to:
self.critic_input_size += sum((self.action_space[role]['acs_space'], )) + self.observation_space[role]
```

`Control-Tasks/shiva/shiva/agents/DDPGAgent.py`:
```
# Change line 35 to:
self.actor_output = (self.discrete, )
# Change line 40 to:
self.actor_output = (self.continuous, )
```

`Control-Tasks/shiva/shiva/learners/MPILearner.py`:
```
# Change line 157 to:
try:
    self.reward_per_episode = sum(rewards.squeeze())
except:
    self.reward_per_episode = rewards.squeeze()
```

## Tensorflow

After calling `python shiva -c <name>` and while the process is running, open another terminal and navigate to `Control-Tasks/shiva/runs/Gym-AsistEnv`. Run the following command:
```
tensorboard --logdir=<BUILD>
```
where `<BUILD>` is the name of the most recently added directory (all of the directories have timestamps in their names that indicate when the process began running.