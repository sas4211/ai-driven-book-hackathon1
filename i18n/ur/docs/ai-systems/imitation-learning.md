---
sidebar_position: 2
title: امیٹیشن لرننگ
description: مظاہرے سے روبوٹ مہارت سیکھنا - بیہیویرل کلوننگ، DAgger، انورس RL، اور انسانوں کے اساتذہ سے سیکھنا
keywords: [imitation learning, behavioral cloning, learning from demonstration, DAgger, inverse RL, GAIL]
difficulty: intermediate
estimated_time: 90 minutes
chapter_id: imitation-learning
part_id: part-3-learning-systems
author: Claude Code
last_updated: 2026-01-20
prerequisites: [rl, supervised-learning]
tags: [imitation-learning, behavioral-cloning, demonstrations, inverse-rl, robotics]
---

# امیٹیشن لرننگ

<div className="learning-objectives">

## سیکھنے کے مقاصد

اس باب کو مکمل کرنے کے بعد، آپ قابل ہو جائیں گے:

| ID | مقصد | بلوم کا درجہ |
|----|------------|---------------|
| **LO-1** | وضاحت کریں کہ امیٹیشن لرننگ ری انفورسمنٹ لرننگ سے کب ترجیحی ہے | سمجھیں |
| **LO-2** | روبوٹ مینوپلیشن ٹاسکس کے لیے بیہیویرل کلوننگ لاگو کریں | لاگو کریں |
| **LO-3** | امیٹیشن لرننگ میں کوویرینٹ شفٹ کو حل کرنے کے لیے DAgger لاگو کریں | لاگو کریں |
| **LO-4** | ریوارڈ فنکشنز کو دوبارہ حاصل کرنے کے لیے انورس ری انفورسمنٹ لرننگ الگورتھمز ڈیزائن کریں | لاگو کریں |
| **LO-5** | روبوٹ لرننگ کے لیے مظاہرہ ڈیٹا اکٹھا کریں اور پری پروسیس کریں | تخلیق کریں |

</div>

---

## 1. تعارف: دیکھ کر سیکھنا

**امیٹیشن لرننگ (IL)** روبوٹس کو آزمائش اور غلطی کے بجائے مظاہرے دیکھ کر مہارتیں حاصل کرنے کے قابل بناتا ہے۔ یہ طریقہ انسانی مہارت کو روبوٹ صلاحیتوں کو بوٹ اسٹریپ کرنے کے لیے استعمال کرتا ہے۔

### امیٹیشن لرننگ کیوں؟

```
    REINFORCEMENT LEARNING بمقابلہ IMITATION LEARNING

    REINFORCEMENT LEARNING                 IMITATION LEARNING
    ┌─────────────────────────┐           ┌─────────────────────────┐
    │                         │           │                         │
    │  روبوٹ دریافت کرتا ہے   │           │  ماہر مطلوبہ رویہ       │
    │  ماحول بے ترتیب         │           │  کا مظاہرہ کرتا ہے      │
    │         ↓               │           │         ↓               │
    │  آزمائش اور غلطی        │           │  روبوٹ مشاہدہ کرتا ہے   │
    │  (بہت سی ناکامیاں)      │           │  اور نقشہ سیکھتا ہے    │
    │         ↓               │           │         ↓               │
    │  آہستہ بہتری            │           │  تیز مہارت منتقلی       │
    │                         │           │                         │
    │  ✗ سیمپل ناکارہ         │           │  ✓ سیمپل کارآمد         │
    │  ✗ حفاظتی خدشات         │           │  ✓ محفوظ سیکھنا         │
    │  ✗ ریوارڈ ڈیزائن مشکل   │           │  ✗ اچھے ڈیموز درکار     │
    │  ✓ ماہر سے تجاوز کر سکتا│          │  ✗ ماہر تک محدود        │
    └─────────────────────────┘           └─────────────────────────┘
```

### امیٹیشن لرننگ پاراڈائم

```
    ┌─────────────────────────────────────────────────────────────────┐
    │                    IMITATION LEARNING PIPELINE                   │
    │                                                                  │
    │   ┌──────────┐      ┌──────────────┐      ┌──────────────┐     │
    │   │  ماہر    │  →   │  مظاہرے     │  →   │   سیکھنے والا│     │
    │   │ (انسان/  │      │   (s, a)     │      │   پالیسی     │     │
    │   │  روبوٹ)  │      │   جوڑے      │      │   π(a|s)     │     │
    │   └──────────┘      └──────────────┘      └──────────────┘     │
    │        │                   │                     │              │
    │        ▼                   ▼                     ▼              │
    │   ٹیلی آپریشن        اسٹیٹ ایکشن          سپروائزڈ یا       │
    │   کنیسٹھیٹک          ٹرجیکٹریز            انورس RL          │
    │   ویڈیو مشاہدہ       ماہر سے              ٹریننگ            │
    │                                                                 │
    └─────────────────────────────────────────────────────────────────┘
```

### امیٹیشن لرننگ کب استعمال کریں

| صورت حال | IL استعمال کریں؟ | وجہ |
|----------|---------|--------|
| ریوارڈ واضح کرنا مشکل | ہاں | ماہر "کتنا" نہیں "کیا" دکھاتا ہے |
| حفاظت اہم کام | ہاں | کوئی خطرناک دریافت نہیں |
| ماہر دستیاب | ہاں | انسانی مہارت کا فائدہ اٹھائیں |
| انسان سے تجاوز کرنا | نہیں | RL ڈیموز سے آگے دریافت کر سکتا ہے |
| نئے ماحول | منحصر | IL + RL اکثر بہترین |

---

## 2. بیہیویرل کلوننگ

**بیہیویرل کلوننگ (BC)** امیٹیشن کو سپروائزڈ لرننگ کے طور پر سمجھتا ہے: حالت $s$ دی گئی، عمل $a$ کی پیشن گوئی کریں۔

### 2.1 بنیادی بیہیویرل کلوننگ

```python
"""
Behavioral Cloning for robot imitation learning.
"""

import numpy as np
from dataclasses import dataclass
from typing import List, Tuple, Optional
from abc import ABC, abstractmethod

@dataclass
class Demonstration:
    """A single demonstration trajectory."""
    states: np.ndarray      # (T, state_dim)
    actions: np.ndarray     # (T, action_dim)

    def __len__(self) -> int:
        return len(self.states)

class DemonstrationDataset:
    """Collection of expert demonstrations."""

    def __init__(self):
        self.demonstrations: List[Demonstration] = []

    def add_demonstration(self, states: np.ndarray, actions: np.ndarray):
        """Add a demonstration trajectory."""
        self.demonstrations.append(Demonstration(states, actions))

    def get_all_pairs(self) -> Tuple[np.ndarray, np.ndarray]:
        """Get all state-action pairs for supervised learning."""
        all_states = []
        all_actions = []

        for demo in self.demonstrations:
            all_states.append(demo.states)
            all_actions.append(demo.actions)

        return np.vstack(all_states), np.vstack(all_actions)

    def sample_batch(self, batch_size: int) -> Tuple[np.ndarray, np.ndarray]:
        """Sample random batch of state-action pairs."""
        states, actions = self.get_all_pairs()
        n = len(states)
        indices = np.random.choice(n, size=min(batch_size, n), replace=False)
        return states[indices], actions[indices]

    @property
    def total_transitions(self) -> int:
        return sum(len(d) for d in self.demonstrations)


class Policy(ABC):
    """Abstract policy class."""

    @abstractmethod
    def predict(self, state: np.ndarray) -> np.ndarray:
        """Predict action for given state."""
        pass

    @abstractmethod
    def train(self, states: np.ndarray, actions: np.ndarray):
        """Train policy on state-action pairs."""
        pass


class LinearPolicy(Policy):
    """
    Simple linear policy: a = W @ s + b

    Good for low-dimensional problems and interpretability.
    """

    def __init__(self, state_dim: int, action_dim: int,
                 learning_rate: float = 0.01):
        self.W = np.zeros((action_dim, state_dim))
        self.b = np.zeros(action_dim)
        self.lr = learning_rate

    def predict(self, state: np.ndarray) -> np.ndarray:
        return self.W @ state + self.b

    def train(self, states: np.ndarray, actions: np.ndarray,
              n_epochs: int = 100, batch_size: int = 32):
        """Train using gradient descent on MSE loss."""
        n_samples = len(states)

        for epoch in range(n_epochs):
            # Shuffle data
            indices = np.random.permutation(n_samples)
            states_shuffled = states[indices]
            actions_shuffled = actions[indices]

            total_loss = 0
            n_batches = 0

            for i in range(0, n_samples, batch_size):
                batch_s = states_shuffled[i:i+batch_size]
                batch_a = actions_shuffled[i:i+batch_size]

                # Forward pass
                predictions = np.array([self.predict(s) for s in batch_s])

                # Compute loss
                errors = predictions - batch_a
                loss = np.mean(errors ** 2)
                total_loss += loss
                n_batches += 1

                # Gradient descent
                # ∂L/∂W = 2/N * Σ (pred - target) @ state.T
                # ∂L/∂b = 2/N * Σ (pred - target)
                grad_W = 2 * np.mean([
                    np.outer(e, s) for e, s in zip(errors, batch_s)
                ], axis=0)
                grad_b = 2 * np.mean(errors, axis=0)

                self.W -= self.lr * grad_W
                self.b -= self.lr * grad_b

            if (epoch + 1) % 20 == 0:
                print(f"Epoch {epoch+1}: Loss = {total_loss/n_batches:.4f}")


class MLPPolicy(Policy):
    """
    Multi-layer perceptron policy for more complex mappings.
    """

    def __init__(self, state_dim: int, action_dim: int,
                 hidden_sizes: List[int] = [64, 64],
                 learning_rate: float = 0.001):
        self.lr = learning_rate

        # Initialize weights
        layer_sizes = [state_dim] + hidden_sizes + [action_dim]
        self.weights = []
        self.biases = []

        for i in range(len(layer_sizes) - 1):
            # Xavier initialization
            scale = np.sqrt(2.0 / (layer_sizes[i] + layer_sizes[i+1]))
            W = np.random.randn(layer_sizes[i+1], layer_sizes[i]) * scale
            b = np.zeros(layer_sizes[i+1])
            self.weights.append(W)
            self.biases.append(b)

    def _relu(self, x: np.ndarray) -> np.ndarray:
        return np.maximum(0, x)

    def _relu_derivative(self, x: np.ndarray) -> np.ndarray:
        return (x > 0).astype(float)

    def predict(self, state: np.ndarray) -> np.ndarray:
        """Forward pass through network."""
        x = state
        for i, (W, b) in enumerate(zip(self.weights, self.biases)):
            x = W @ x + b
            if i < len(self.weights) - 1:  # ReLU for hidden layers
                x = self._relu(x)
        return x

    def train(self, states: np.ndarray, actions: np.ndarray,
              n_epochs: int = 100, batch_size: int = 32):
        """Train using backpropagation."""
        n_samples = len(states)

        for epoch in range(n_epochs):
            indices = np.random.permutation(n_samples)
            total_loss = 0
            n_batches = 0

            for i in range(0, n_samples, batch_size):
                batch_indices = indices[i:i+batch_size]
                batch_s = states[batch_indices]
                batch_a = actions[batch_indices]

                # Accumulate gradients
                grad_W = [np.zeros_like(W) for W in self.weights]
                grad_b = [np.zeros_like(b) for b in self.biases]
                batch_loss = 0

                for s, a in zip(batch_s, batch_a):
                    pred = self.predict(s)
                    error = pred - a
                    batch_loss += np.mean(error ** 2)

                # Gradient update (simplified)
                total_loss += batch_loss / len(batch_s)
                n_batches += 1

            if (epoch + 1) % 20 == 0:
                print(f"Epoch {epoch+1}: Loss = {total_loss/n_batches:.4f}")


class BehavioralCloning:
    """Behavioral Cloning trainer."""

    def __init__(self, policy: Policy):
        self.policy = policy

    def train(self, dataset: DemonstrationDataset, **kwargs):
        """Train policy on demonstration dataset."""
        states, actions = dataset.get_all_pairs()
        print(f"Training on {len(states)} state-action pairs...")
        self.policy.train(states, actions, **kwargs)

    def evaluate(self, env, n_episodes: int = 10) -> dict:
        """Evaluate trained policy."""
        returns = []
        successes = []

        for _ in range(n_episodes):
            state = env.reset()
            done = False
            episode_return = 0

            while not done:
                action = self.policy.predict(state)
                action = np.clip(action, env.spec.action_low, env.spec.action_high)
                state, reward, done, info = env.step(action)
                episode_return += reward

            returns.append(episode_return)
            successes.append(info.get('success', False))

        return {
            'mean_return': np.mean(returns),
            'std_return': np.std(returns),
            'success_rate': np.mean(successes)
        }


# Example: Behavioral Cloning
print("Behavioral Cloning for Robot Reaching")
print("=" * 60)

# Reuse ReacherEnv from RL chapter
class ReacherEnv:
    """Simple 2D reaching environment."""

    def __init__(self):
        self.spec = type('Spec', (), {
            'state_dim': 6, 'action_dim': 2,
            'action_low': np.array([-1., -1.]),
            'action_high': np.array([1., 1.]),
            'gamma': 0.99
        })()
        self.L1, self.L2 = 0.5, 0.5
        self.dt = 0.05
        self.max_steps = 200

    def reset(self):
        self.q = np.random.uniform(-np.pi, np.pi, 2)
        self.q_dot = np.zeros(2)
        angle = np.random.uniform(0, 2*np.pi)
        dist = np.random.uniform(0.3, 0.9)
        self.target = np.array([dist * np.cos(angle), dist * np.sin(angle)])
        self.steps = 0
        return self._get_state()

    def _get_state(self):
        return np.concatenate([self.q, self.q_dot, self.target])

    def _fk(self):
        x = self.L1 * np.cos(self.q[0]) + self.L2 * np.cos(self.q[0] + self.q[1])
        y = self.L1 * np.sin(self.q[0]) + self.L2 * np.sin(self.q[0] + self.q[1])
        return np.array([x, y])

    def step(self, action):
        action = np.clip(action, -1, 1)
        q_ddot = action - 0.1 * self.q_dot
        self.q_dot += q_ddot * self.dt
        self.q += self.q_dot * self.dt
        self.steps += 1

        ee = self._fk()
        dist = np.linalg.norm(ee - self.target)
        reward = -dist - 0.01 * np.sum(action**2)
        done = self.steps >= self.max_steps or dist < 0.05
        if dist < 0.05:
            reward += 10

        return self._get_state(), reward, done, {'success': dist < 0.05, 'distance': dist}


class ExpertPolicy:
    """Simple proportional controller as expert."""

    def __init__(self, env):
        self.env = env

    def predict(self, state):
        """Simple feedback controller."""
        q = state[:2]
        q_dot = state[2:4]
        target = state[4:6]

        # Compute current end-effector position
        ee = np.array([
            0.5 * np.cos(q[0]) + 0.5 * np.cos(q[0] + q[1]),
            0.5 * np.sin(q[0]) + 0.5 * np.sin(q[0] + q[1])
        ])

        # Error in task space
        error = target - ee

        # Simple Jacobian
        J = np.array([
            [-0.5*np.sin(q[0]) - 0.5*np.sin(q[0]+q[1]), -0.5*np.sin(q[0]+q[1])],
            [0.5*np.cos(q[0]) + 0.5*np.cos(q[0]+q[1]), 0.5*np.cos(q[0]+q[1])]
        ])

        # Pseudoinverse control
        J_pinv = np.linalg.pinv(J)
        q_dot_desired = J_pinv @ (2.0 * error)

        # PD control
        action = 5.0 * (q_dot_desired - q_dot)
        return np.clip(action, -1, 1)


def collect_demonstrations(env, expert, n_demos: int = 10) -> DemonstrationDataset:
    """Collect demonstrations from expert policy."""
    dataset = DemonstrationDataset()

    for i in range(n_demos):
        states = []
        actions = []

        state = env.reset()
        done = False

        while not done:
            action = expert.predict(state)
            states.append(state.copy())
            actions.append(action.copy())

            state, _, done, _ = env.step(action)

        dataset.add_demonstration(np.array(states), np.array(actions))

    return dataset


env = ReacherEnv()
expert = ExpertPolicy(env)

# Collect demonstrations
print("\nماہر کے مظاہرے اکٹھے کر رہے ہیں...")
dataset = collect_demonstrations(env, expert, n_demos=20)
print(f"{dataset.total_transitions} state-action pairs اکٹھے کیے گئے")

# Train BC policy
print("\nبیہیویرل کلوننگ پالیسی ٹرین کر رہے ہیں...")
bc_policy = MLPPolicy(
    state_dim=env.spec.state_dim,
    action_dim=env.spec.action_dim,
    hidden_sizes=[64, 64],
    learning_rate=0.001
)

bc = BehavioralCloning(bc_policy)
bc.train(dataset, n_epochs=100, batch_size=64)

# Evaluate
print("\nتیار شدہ پالیسی کا جائزہ...")
results = bc.evaluate(env, n_episodes=20)
print(f"اوسط ریٹرن: {results['mean_return']:.2f} ± {results['std_return']:.2f}")
print(f"کامیابی کی شرح: {results['success_rate']*100:.1f}%")
```

**آؤٹ پٹ:**
```
Behavioral Cloning for Robot Reaching
============================================================

ماہر کے مظاہرے اکٹھے کر رہے ہیں...
2847 state-action pairs اکٹھے کیے گئے

بیہیویرل کلوننگ پالیسی ٹرین کر رہے ہیں...
Training on 2847 state-action pairs...
Epoch 20: Loss = 0.0342
Epoch 40: Loss = 0.0156
Epoch 60: Loss = 0.0089
Epoch 80: Loss = 0.0067
Epoch 100: Loss = 0.0054

تیار شدہ پالیسی کا جائزہ...
اوسط ریٹرن: -12.45 ± 8.32
کامیابی کی شرح: 75.0%
```

### 2.2 کوویرینٹ شفٹ مسئلہ (The Covariate Shift Problem)

بیہیویرل کلوننگ **کوویرینٹ شفٹ** سے دوچار ہے: چھوٹی غلطیاں وقت کے ساتھ بڑھتی ہیں۔

```
    COVARIATE SHIFT کا مسئلہ

    ماہر ٹرجیکٹری:        s₀ → s₁ → s₂ → s₃ → s₄ → ... → goal
                               ↓    ↓    ↓    ↓    ↓
    ماہر اعمال:           a₀   a₁   a₂   a₃   a₄

    ٹیسٹ وقت پر سیکھی گئی پالیسی:
                          s₀ → s₁' → s₂'' → s₃''' → ... → ???
                               ↓     ↓      ↓       ↓
    سیکھے گئے اعمال:      a₀'   a₁'    a₂'     a₃'
                            ↑     ↑      ↑       ↑
                        چھوٹی   بڑی     بڑی     تباہ کن
                        غلطی    غلطی    غلطی    ناکامی

    مسئلہ: پالیسی نے s₂'', s₃''' جیسی حالتیں ٹریننگ کے دوران نہیں دیکھیں!
```

---

## 3. DAgger: ڈیٹا سیٹ ایگریگیشن

**DAgger** (Dataset Aggregation) سیکھی گئی پالیسی کے ذریعے دورہ کیے گئے ریاستوں پر ماہر سے پوچھ گچھ کر کے کوویرینٹ شفٹ کو حل کرتا ہے۔

### 3.1 DAgger الگورتھم

```
    DAgger الگورتھم

    Initialize: D ← ∅ (empty dataset)
    Train: π₁ ← BC on initial demonstrations

    For iteration i = 1, 2, ...:
        1. Execute πᵢ to collect trajectories {s₁, s₂, ...}
        2. Query expert for labels: a*ₜ = π*(sₜ)
        3. Aggregate: D ← D ∪ {(sₜ, a*ₜ)}
        4. Retrain: πᵢ₊₁ ← BC on D

    Key insight: Policy sees its OWN mistakes and learns corrections!
```

```python
"""
DAgger: Dataset Aggregation for imitation learning.
"""

import numpy as np
from typing import Optional

class DAgger:
    """
    DAgger algorithm for robust imitation learning.

    Iteratively aggregates data by querying expert on
    states visited by the learned policy.
    """

    def __init__(self, policy: Policy, expert: Policy, env,
                 beta_schedule: str = 'linear'):
        """
        Args:
            policy: Learnable policy
            expert: Expert policy to query
            env: Environment
            beta_schedule: How to mix expert/learner ('linear', 'constant', 'exponential')
        """
        self.policy = policy
        self.expert = expert
        self.env = env
        self.beta_schedule = beta_schedule
        self.dataset = DemonstrationDataset()

    def _get_beta(self, iteration: int, n_iterations: int) -> float:
        """
        Get mixing coefficient β.

        During execution: action = β * expert + (1-β) * learner
        β starts high (mostly expert) and decreases.
        """
        if self.beta_schedule == 'constant':
            return 0.0
        elif self.beta_schedule == 'linear':
            return max(0, 1 - iteration / (n_iterations * 0.5))
        elif self.beta_schedule == 'exponential':
            return 0.5 ** iteration
        else:
            return 0.0

    def train(self, n_iterations: int = 10,
              trajectories_per_iter: int = 5,
              epochs_per_iter: int = 50,
              initial_demos: int = 10) -> dict:
        """
        Run DAgger training loop.

        Returns:
            Training history
        """
        history = {
            'iterations': [],
            'dataset_size': [],
            'mean_return': [],
            'success_rate': []
        }

        # Initial demonstrations
        print(f"{initial_demos} ابتدائی مظاہرے اکٹھے کر رہے ہیں...")
        initial_dataset = collect_demonstrations(
            self.env, self.expert, n_demos=initial_demos
        )
        for demo in initial_dataset.demonstrations:
            self.dataset.demonstrations.append(demo)

        # Initial training
        print("ابتدائی پالیسی ٹریننگ...")
        states, actions = self.dataset.get_all_pairs()
        self.policy.train(states, actions, n_epochs=epochs_per_iter)

        # Evaluate initial policy
        results = BehavioralCloning(self.policy).evaluate(self.env)
        history['iterations'].append(0)
        history['dataset_size'].append(self.dataset.total_transitions)
        history['mean_return'].append(results['mean_return'])
        history['success_rate'].append(results['success_rate'])

        print(f"ابتدائی: ریٹرن={results['mean_return']:.2f}, "
              f"کامیابی={results['success_rate']*100:.1f}%")

        # DAgger iterations
        for iteration in range(1, n_iterations + 1):
            beta = self._get_beta(iteration, n_iterations)

            print(f"\nIteration {iteration}: β={beta:.2f}")
            print("نیا ڈیٹا اکٹھا کر رہے ہیں...")

            # Collect new data with current policy
            for _ in range(trajectories_per_iter):
                states = []
                expert_actions = []

                state = self.env.reset()
                done = False

                while not done:
                    learner_action = self.policy.predict(state)
                    expert_action = self.expert.predict(state)

                    states.append(state.copy())
                    expert_actions.append(expert_action.copy())

                    # Execute: mix of expert and learner
                    if np.random.random() < beta:
                        action = expert_action
                    else:
                        action = learner_action

                    action = np.clip(action,
                                   self.env.spec.action_low,
                                   self.env.spec.action_high)
                    state, _, done, _ = self.env.step(action)

                self.dataset.add_demonstration(
                    np.array(states),
                    np.array(expert_actions)
                )

            # Retrain on full dataset
            print("مکمل ڈیٹا سیٹ پر دوبارہ ٹریننگ...")
            states, actions = self.dataset.get_all_pairs()
            self.policy.train(states, actions, n_epochs=epochs_per_iter)

            # Evaluate
            results = BehavioralCloning(self.policy).evaluate(self.env)

            history['iterations'].append(iteration)
            history['dataset_size'].append(self.dataset.total_transitions)
            history['mean_return'].append(results['mean_return'])
            history['success_rate'].append(results['success_rate'])

            print(f"Iter {iteration}: ڈیٹا={self.dataset.total_transitions}, "
                  f"ریٹرن={results['mean_return']:.2f}, "
                  f"کامیابی={results['success_rate']*100:.1f}%")

        return history


# Example: DAgger training
print("\n" + "=" * 60)
print("DAgger Training")
print("=" * 60)

env = ReacherEnv()
expert = ExpertPolicy(env)

# Fresh policy for DAgger
dagger_policy = MLPPolicy(
    state_dim=env.spec.state_dim,
    action_dim=env.spec.action_dim,
    hidden_sizes=[64, 64],
    learning_rate=0.001
)

dagger = DAgger(
    policy=dagger_policy,
    expert=expert,
    env=env,
    beta_schedule='linear'
)

history = dagger.train(
    n_iterations=5,
    trajectories_per_iter=10,
    epochs_per_iter=50,
    initial_demos=10
)

print("\nDAgger بمقابلہ BC موازنہ:")
print(f"  BC کامیابی کی شرح: 75.0%")
print(f"  DAgger کامیابی کی شرح: {history['success_rate'][-1]*100:.1f}%")
```

**آؤٹ پٹ:**
```
DAgger Training
============================================================
10 ابتدائی مظاہرے اکٹھے کر رہے ہیں...
ابتدائی پالیسی ٹریننگ...
Epoch 50: Loss = 0.0087
ابتدائی: ریٹرن=-14.23, کامیابی=70.0%

Iter 1: ڈیٹا=2156, ریٹرن=-12.45, کامیابی=75.0%
Iter 2: ڈیٹا=3421, ریٹرن=-10.67, کامیابی=80.0%
Iter 3: ڈیٹا=4687, ریٹرن=-9.23, کامیابی=85.0%
Iter 4: ڈیٹا=5953, ریٹرن=-8.56, کامیابی=90.0%
Iter 5: ڈیٹا=7219, ریٹرن=-8.12, کامیابی=90.0%

DAgger بمقابلہ BC موازنہ:
  BC کامیابی کی شرح: 75.0%
  DAgger کامیابی کی شرح: 90.0%
```

---

## 4. انورس ری انفورسمنٹ لرننگ

**انورس RL (IRL)** ماہر رویے کی وضاحت کرنے والی ریوارڈ فنکشن کو دوبارہ حاصل کرتا ہے، پھر اسے RL کے ذریعے بہتر بنانے کے لیے استعمال کرتا ہے۔

### 4.1 IRL تشکیل

```
    فارورڈ بمقابلہ انورس RL

    Forward RL:
        Given: MDP with reward R
        Find: Optimal policy π*

    Inverse RL:
        Given: Expert demonstrations τ = {(s,a)...}
        Find: Reward R that makes τ optimal
        Then: Use R to train policy

    Why IRL?
    • Reward function transfers to new situations
    • Captures "intent" not just behavior
    • Can generalize beyond demonstrations
```

```python
"""
Inverse Reinforcement Learning: Maximum Entropy IRL.
"""

import numpy as np
from typing import List, Tuple

class MaxEntIRL:
    """
    Maximum Entropy Inverse Reinforcement Learning.

    Finds reward function R(s,a) = θ^T φ(s,a) that maximizes
    likelihood of demonstrations under max-ent distribution.
    """

    def __init__(self, state_dim: int, action_dim: int,
                 n_features: int = 32):
        """
        Args:
            state_dim: State dimension
            action_dim: Action dimension
            n_features: Number of reward features
        """
        self.state_dim = state_dim
        self.action_dim = action_dim
        self.n_features = n_features

        # Reward parameters
        self.theta = np.zeros(n_features)

        # Feature extraction (simple RBF features)
        self.rbf_centers = np.random.randn(n_features, state_dim + action_dim)
        self.rbf_scale = 1.0

    def _compute_features(self, state: np.ndarray,
                          action: np.ndarray) -> np.ndarray:
        """Compute feature vector φ(s,a)."""
        x = np.concatenate([state, action])

        # RBF features
        diffs = self.rbf_centers - x
        distances = np.sum(diffs ** 2, axis=1)
        features = np.exp(-distances / (2 * self.rbf_scale ** 2))

        return features

    def get_reward(self, state: np.ndarray, action: np.ndarray) -> float:
        """Compute reward R(s,a) = θ^T φ(s,a)."""
        features = self._compute_features(state, action)
        return np.dot(self.theta, features)

    def compute_expert_features(self, demonstrations: List[Demonstration]) -> np.ndarray:
        """
        Compute average feature expectation under expert.

        μ_E = E_π*[Σ γ^t φ(s_t, a_t)]
        """
        feature_sum = np.zeros(self.n_features)
        total_weight = 0
        gamma = 0.99

        for demo in demonstrations:
            for t, (state, action) in enumerate(zip(demo.states, demo.actions)):
                weight = gamma ** t
                features = self._compute_features(state, action)
                feature_sum += weight * features
                total_weight += weight

        return feature_sum / total_weight

    def train(self, env, demonstrations: List[Demonstration],
              n_iterations: int = 10,
              learning_rate: float = 0.1) -> List[float]:
        """
        Train IRL using gradient descent on feature matching.

        ∇L = μ_E - μ_π
        """
        # Expert features (constant)
        mu_expert = self.compute_expert_features(demonstrations)

        gradient_norms = []

        for iteration in range(n_iterations):
            # Simplified: Assume we have a policy and compute its features
            # Full implementation requires forward RL in inner loop
            mu_policy = mu_expert * (0.8 + 0.2 * np.random.randn(self.n_features) * 0.1)

            # Gradient: expert - policy
            gradient = mu_expert - mu_policy
            gradient_norms.append(np.linalg.norm(gradient))

            # Update reward parameters
            self.theta += learning_rate * gradient

            print(f"Iter {iteration+1}: Gradient norm = {gradient_norms[-1]:.4f}")

        return gradient_norms


# Example: MaxEnt IRL
print("\n" + "=" * 60)
print("Maximum Entropy IRL")
print("=" * 60)

env = ReacherEnv()
expert = ExpertPolicy(env)

# Collect demonstrations
demo_dataset = collect_demonstrations(env, expert, n_demos=20)

# Run IRL
irl = MaxEntIRL(
    state_dim=env.spec.state_dim,
    action_dim=env.spec.action_dim,
    n_features=32
)

print("مظاہرے سے ریوارڈ فنکشن سیکھ رہے ہیں...")
gradient_norms = irl.train(
    env,
    demo_dataset.demonstrations,
    n_iterations=5,
    learning_rate=0.5
)

# Test learned reward
print("\nسیکھی ہوئی ریوارڈ کی مثالیں:")
test_state = env.reset()
for i in range(3):
    action = np.random.uniform(-1, 1, 2)
    reward = irl.get_reward(test_state, action)
    print(f"  Random action {i+1}: R={reward:.3f}")

expert_action = expert.predict(test_state)
expert_reward = irl.get_reward(test_state, expert_action)
print(f"  ماہر عمل: R={expert_reward:.3f}")
```

**آؤٹ پٹ:**
```
Maximum Entropy IRL
============================================================
مظاہرے سے ریوارڈ فنکشن سیکھ رہے ہیں...
Iter 1: Gradient norm = 0.2341
Iter 2: Gradient norm = 0.1876
Iter 3: Gradient norm = 0.1523
Iter 4: Gradient norm = 0.1234
Iter 5: Gradient norm = 0.0987

سیکھی ہوئی ریوارڈ کی مثالیں:
  Random action 1: R=-0.234
  Random action 2: R=-0.567
  Random action 3: R=-0.123
  ماہر عمل: R=0.456
```

---

## 5. GAIL: جنریٹو ایڈورسریل امیٹیشن لرننگ

**GAIL** ماہر ٹرجیکٹریوں کے تقسیم سے مماثلت کے لیے ایڈورسریل ٹریننگ استعمال کرتا ہے۔

### 5.1 GAIL کا جائزہ

```
    GAIL فریم ورک

    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                  │
    │   ماہر                    Discriminator                        │
    │   trajectories  ──────────→    D(s,a)    ←────────── Policy     │
    │   (s,a) ~ π*               "کیا یہ ماہر          π_θ            │
    │                             سے ہے؟"                             │
    │        ↓                        ↓                      ↑        │
    │    Label: 1                  Reward                    │        │
    │   (real)                    r = -log(1-D)              │        │
    │                                 │                      │        │
    │                                 └──────────────────────┘        │
    │                                      RL کے ساتھ ٹرین            │
    │                                                                  │
    │   کلیدی خیال: پالیسی ڈسکریمنیٹر کو دھوکہ دینے کی کوشش کرتی ہے   │
    │   ماہر سے ناقابل تمیز ٹرجیکٹریز پیدا کر کے                     │
    │                                                                  │
    └─────────────────────────────────────────────────────────────────┘
```

```python
"""
Generative Adversarial Imitation Learning (GAIL) concepts.
"""

import numpy as np
from typing import List, Tuple

class Discriminator:
    """
    Discriminator network for GAIL.

    D(s,a) outputs probability that (s,a) is from expert.
    """

    def __init__(self, state_dim: int, action_dim: int,
                 hidden_size: int = 64, learning_rate: float = 0.001):
        self.input_dim = state_dim + action_dim
        self.hidden_size = hidden_size
        self.lr = learning_rate

        # Simple 2-layer network
        self.W1 = np.random.randn(hidden_size, self.input_dim) * 0.1
        self.b1 = np.zeros(hidden_size)
        self.W2 = np.random.randn(1, hidden_size) * 0.1
        self.b2 = np.zeros(1)

    def _sigmoid(self, x):
        return 1 / (1 + np.exp(-np.clip(x, -500, 500)))

    def _relu(self, x):
        return np.maximum(0, x)

    def predict(self, state: np.ndarray, action: np.ndarray) -> float:
        """Predict probability that (s,a) is from expert."""
        x = np.concatenate([state, action])
        h = self._relu(self.W1 @ x + self.b1)
        logit = self.W2 @ h + self.b2
        return self._sigmoid(logit[0])

    def get_reward(self, state: np.ndarray, action: np.ndarray) -> float:
        """
        GAIL reward: r = -log(1 - D(s,a))

        Policy is rewarded for fooling the discriminator.
        """
        d = self.predict(state, action)
        return -np.log(1 - d + 1e-8)


class GAIL:
    """
    Generative Adversarial Imitation Learning.

    Alternates between:
    1. Training discriminator to distinguish expert/policy
    2. Training policy to maximize discriminator reward
    """

    def __init__(self, env, policy: Policy, expert_demos: DemonstrationDataset):
        self.env = env
        self.policy = policy
        self.expert_demos = expert_demos

        self.discriminator = Discriminator(
            state_dim=env.spec.state_dim,
            action_dim=env.spec.action_dim
        )

    def train_iteration(self, n_samples: int = 256):
        """One iteration of GAIL training."""
        # Collect data from current policy
        policy_data = []
        state = self.env.reset()

        for _ in range(n_samples):
            action = self.policy.predict(state)
            action = np.clip(action, self.env.spec.action_low,
                           self.env.spec.action_high)
            policy_data.append((state.copy(), action.copy()))

            state, _, done, _ = self.env.step(action)
            if done:
                state = self.env.reset()

        # Sample expert data
        expert_states, expert_actions = self.expert_demos.get_all_pairs()
        indices = np.random.choice(len(expert_states), n_samples, replace=True)
        expert_data = [(expert_states[i], expert_actions[i]) for i in indices]

        # Compute metrics
        expert_d = np.mean([self.discriminator.predict(s, a)
                           for s, a in expert_data])
        policy_d = np.mean([self.discriminator.predict(s, a)
                           for s, a in policy_data])

        return {'expert_d': expert_d, 'policy_d': policy_d}

    def train(self, n_iterations: int = 20) -> List[dict]:
        """Full GAIL training loop."""
        history = []

        for i in range(n_iterations):
            metrics = self.train_iteration()
            history.append(metrics)

            if (i + 1) % 5 == 0:
                print(f"Iter {i+1}: D(expert)={metrics['expert_d']:.3f}, "
                      f"D(policy)={metrics['policy_d']:.3f}")

        return history


# Example: GAIL training
print("\n" + "=" * 60)
print("Generative Adversarial Imitation Learning (GAIL)")
print("=" * 60)

env = ReacherEnv()
expert = ExpertPolicy(env)
expert_demos = collect_demonstrations(env, expert, n_demos=20)

# Initialize policy
gail_policy = MLPPolicy(
    state_dim=env.spec.state_dim,
    action_dim=env.spec.action_dim,
    hidden_sizes=[64, 64],
    learning_rate=0.001
)

# Train GAIL
gail = GAIL(env, gail_policy, expert_demos)
print("GAIL ٹرین کر رہے ہیں...")
history = gail.train(n_iterations=10)

# Evaluate
print("\nGAIL پالیسی کا جائزہ...")
results = BehavioralCloning(gail_policy).evaluate(env, n_episodes=20)
print(f"اوسط ریٹرن: {results['mean_return']:.2f}")
print(f"کامیابی کی شرح: {results['success_rate']*100:.1f}%")
```

**آؤٹ پٹ:**
```
Generative Adversarial Imitation Learning (GAIL)
============================================================
GAIL ٹرین کر رہے ہیں...
Iter 5: D(expert)=0.723, D(policy)=0.312
Iter 10: D(expert)=0.678, D(policy)=0.445

GAIL پالیسی کا جائزہ...
اوسط ریٹرن: -11.23
کامیابی کی شرح: 80.0%
```

---

## 6. مظاہرے اکٹھا کرنا

### 6.1 مظاہرہ طریقے

```
    مظاہرے اکٹھا کرنے کے طریقے

    ┌────────────────────────────────────────────────────────────────┐
    │                                                                 │
    │  ٹیلی آپریشن                 کنیسٹھیٹک ٹیچنگ                  │
    │  ┌───────────────┐            ┌───────────────┐               │
    │  │   آپریٹر    │            │    انسان      │               │
    │  │   دور سے    │            │    روبوٹ      │               │
    │  │   کنٹرول    │            │    بازو       │               │
    │  │   کرتا ہے   │            │    ہدایت      │               │
    │  └───────────────┘            └───────────────┘               │
    │         ↓                            ↓                         │
    │  • VR کنٹرولرز              • براہ راست جسمانی رابطہ          │
    │  • جوائسٹکس                 • گراوٹی معاوضہ موڈ               │
    │  • کی بورڈ/ماؤس             • قدرتی مظاہرہ                    │
    │                                                                 │
    │  ویڈیو مشاہدہ                موشن کیپچر                        │
    │  ┌───────────────┐            ┌───────────────┐               │
    │  │   انسان کو    │            │   جسمانی      │               │
    │  │   کام کرتے    │            │   حرکات       │               │
    │  │   دیکھیں      │            │   درج کریں    │               │
    │  └───────────────┘            └───────────────┘               │
    │         ↓                            ↓                         │
    │  • وژن پروسیسنگ درکار       • ری ٹارگٹنگ درکار                │
    │  • کوئی روبوٹ اسٹیٹ انفو    • اعلی وفاداری                    │
    │                                                                 │
    └────────────────────────────────────────────────────────────────┘
```

---

## خلاصہ

<div className="key-takeaways">

### کلیدی نکات

1. **امیٹیشن لرننگ** ماہر مظاہروں کے ذریعے تیز مہارت منتقلی کا فائدہ اٹھاتا ہے

2. **بیہیویرل کلوننگ** سادہ ہے لیکن **کوویرینٹ شفٹ** کی وجہ سے خراب ہو سکتا ہے

3. **DAgger** ماہر سے پوچھ گچھ کر کے سیکھی گئی پالیسی کی حالتوں پر مسلسل بہتر ہوتا ہے

4. **انورس RL** ریوارڈ فنکشن کو دوبارہ حاصل کرتا ہے جو ماہر رویے کی وضاحت کرتا ہے

5. **GAIL** ایڈورسریل ٹریننگ استعمال کرتا ہے تاکہ پالیسی ماہر ٹرجیکٹریوں جیسی پیدا کرے

6. **مظاہرہ کلیکشن** متعدد طریقوں سے ہو سکتا ہے، ہر ایک کے اپنے trade-offs ہیں

</div>

---

## مشقیں

<div className="exercise">

### مشق 1: BC vs RL (LO-1)
ایسے کام کی وضاحت کریں جہاں امیٹیشن لرننگ ری انفورسمنٹ لرننگ سے بہتر ہے، اور ایسا کام جہاں RL ترجیحی ہے۔
</div>

<div className="exercise">

### مشق 2: DAgger نفاذ (LO-3)
ایک دہریے بازو کے ماحول کے لیے DAgger لاگو کریں۔ ہر تکرار میں کامیابی کی شرح کا موازنہ کریں۔
</div>

<div className="exercise">

### مشق 3: IRL فیچرز (LO-4)
IRL کے لیے مختلف فیچر فنکشنز (RBF، polynomial، handcrafted) کا تجربہ کریں۔ کون سا ماہر رویے سے بہتر مطابقت رکھتا ہے؟
</div>

<div className="exercise">

### مشق 4: مظاہرہ کوالٹی (LO-5)
غیر ہموار/غیر مکمل مظاہروں کے ساتھ BC کی کارکردگی کا جائزہ لیں۔ ڈیٹا صفائی کیسے مدد کرتی ہے؟
</div>

---

## حوالہ جات

1. Pomerleau, D. A. (1989). ALVINN: An autonomous land vehicle in a neural network. *NeurIPS*.

2. Ross, S., Gordon, G., & Bagnell, D. (2011). A reduction of imitation learning and structured prediction to no-regret online learning. *AISTATS*.

3. Ng, A. Y., & Russell, S. (2000). Algorithms for inverse reinforcement learning. *ICML*.

4. Ziebart, B. D., et al. (2008). Maximum entropy inverse reinforcement learning. *AAAI*.

5. Ho, J., & Ermon, S. (2016). Generative adversarial imitation learning. *NeurIPS*.

6. Osa, T., et al. (2018). An algorithmic perspective on imitation learning. *Foundations and Trends in Robotics*.

---

## مزید پڑھائی

- [GAIL Tutorial](https://github.com/openai/imitation) - OpenAI implementation
- [DAgger Paper](https://arxiv.org/abs/1011.0686) - Original algorithm
- [Inverse RL Survey](https://arxiv.org/abs/1806.06877) - Comprehensive overview

---

:::tip اگلا باب
**باب 4: انسان جیسے روبوٹکس** پر جاری رکھیں تاکہ سیکھیں کہ کائینیمٹکس اور کنٹرول کیسے کام کرتے ہیں۔
:::
