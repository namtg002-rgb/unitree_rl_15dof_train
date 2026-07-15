# Unitree RL Lab lower15 velocity 학습 및 IsaacSim keyboard render 기록

작성일: 2026-07-15  
목표: G1에서 상체 14DoF는 static pose로 유지하고, 다리 12DoF + 허리 3DoF, 총 15DoF만 action으로 사용해서 velocity command를 추종하는 policy 학습

## 현재 핵심 아이디어

이 policy는 상체 teleop과 결합하기 전에, 하체 + 허리만으로 안정적으로 이동하는 base policy를 만들기 위한 것이다.

- Action: lower 12DoF + waist 3DoF = 15DoF
- Upper body 14DoF: action에서 제외
- Episode reset마다 상체 14DoF pose를 랜덤하게 바꿔서 학습
- Command는 `[vx, vy, wz]`가 동시에 들어간다
  - 앞으로 걸으면서 회전
  - 옆으로 움직이면서 회전
  - 제자리 회전
  - 대각 이동
  모두 학습 분포에 포함된다.

## 현재 학습 command range

```text
vx: -0.5 ~ +1.0 m/s
vy: -0.3 ~ +0.3 m/s
wz: -0.5 ~ +0.5 rad/s
```

여기서 `wz`는 yaw 방향 회전 속도이다.

## 주요 파일

Task config:

```text
/home/namtg002/sonic_teleop/external/unitree_rl_lab/source/unitree_rl_lab/unitree_rl_lab/tasks/locomotion/robots/g1/29dof/lower15_velocity_env_cfg.py
```

Train runner:

```text
/home/namtg002/sonic_teleop/scripts/run_unitree_lower15_train.sh
```

Keyboard render/play runner:

```text
/home/namtg002/sonic_teleop/scripts/run_unitree_lower15_keyboard_play.sh
```

직접 실행되는 play script:

```text
/home/namtg002/sonic_teleop/external/unitree_rl_lab/scripts/rsl_rl/play_lower15_keyboard.py
```

## Action 구성

`LOWER15_JOINT_NAMES` 순서:

```text
left_hip_pitch_joint
right_hip_pitch_joint
waist_yaw_joint
left_hip_roll_joint
right_hip_roll_joint
waist_roll_joint
left_hip_yaw_joint
right_hip_yaw_joint
waist_pitch_joint
left_knee_joint
right_knee_joint
left_ankle_pitch_joint
right_ankle_pitch_joint
left_ankle_roll_joint
right_ankle_roll_joint
```

즉 허리 3DoF도 policy action에 포함되어 있다. 상체 14DoF는 action에 없다.

## 상체 pose randomization

상체 14DoF는 episode reset마다 `UPPER14_POSE_BANK`에서 하나를 뽑아 고정한다.

현재 pose bank에는 다음 타입들이 포함되어 있다.

- default-ish relaxed pose
- arms down
- arms slightly forward
- left-forward/right-down
- right-forward/left-down
- both arms forward
- left arm open/right relaxed
- right arm open/left relaxed
- guard-ish asymmetric pose
- opposite guard-ish asymmetric pose

즉 좌우 대칭 pose만 있는 것이 아니라, 좌우 비대칭 pose도 포함되어 있다.

## 유지 중인 추가 reward

기존 Unitree G1 velocity reward에 아래 항을 추가/강화했다.

### 1. root와 torso/head proxy의 XY 위치 일치

```text
torso_root_xy_offset
```

G1 asset에서 명확한 `head_link`를 안정적으로 쓰기 어려워 현재는 `torso_link`를 head/upper-body proxy로 사용한다.

의도:

- root/pelvis와 상체 중심이 XY 평면에서 멀어지지 않게 함
- 몸이 뒤로 크게 젖혀지는 해를 줄임
- 허리가 과하게 꺾여서 균형을 잡는 것을 방지

### 2. root와 torso/head proxy의 상대 선속도 감소

```text
torso_root_relative_lin_vel
```

의도:

- 상체가 root와 따로 출렁이지 않게 함
- 상체 pose는 랜덤이지만, episode 중에는 그 pose가 최대한 유지되도록 함
- 절대적으로 머리를 정지시키는 reward가 아니라, root와 같이 움직이도록 하는 relative velocity penalty

### 3. 상체 joint deviation 강화

```text
joint_deviation_arms
```

상체 14DoF는 action에서 제외되어 있기 때문에, 상체 pose가 중력에 의해 축 처지지 않도록 deviation penalty를 강화했다.

### 4. 허리 joint deviation

```text
joint_deviation_waists
```

허리는 action에 포함되어 있지만, 필요 이상으로 크게 꺾이지 않도록 기본 pose 근처를 선호하게 한다. 다만 허리 3DoF는 policy가 사용할 수 있다.

## 학습 시작 명령어

처음부터 새로 학습할 때:

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate isaaclab_unitree

cd /home/namtg002/sonic_teleop
./scripts/run_unitree_lower15_train.sh \
  --num_envs 4096
```

주의:

- 새 학습이면 `--resume`을 붙이지 않는다.
- 기존 checkpoint에서 이어가려면 그때만 `--resume --load_run ... --checkpoint ...`를 붙인다.

## TensorBoard 확인

TensorBoard 실행:

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate isaaclab_unitree

cd /home/namtg002/sonic_teleop/external/unitree_rl_lab
tensorboard \
  --logdir logs/rsl_rl/unitree_g1_29dof_lower15_velocity \
  --host 0.0.0.0 \
  --port 6006
```

브라우저:

```text
http://localhost:6006
```

주로 볼 것:

- `Train/mean_reward`
- `Train/mean_episode_length`
- velocity tracking 관련 reward
- torso/root 관련 reward가 너무 과하게 policy를 묶고 있지 않은지

## 현재 기록된 최신 run/checkpoint

현재 확인된 run:

```text
2026-07-15_15-20-42
```

현재 확인된 최신 checkpoint:

```text
model_10400.pt
```

전체 경로:

```text
/home/namtg002/sonic_teleop/external/unitree_rl_lab/logs/rsl_rl/unitree_g1_29dof_lower15_velocity/2026-07-15_15-20-42/model_10400.pt
```

최신 checkpoint 확인 명령:

```bash
find /home/namtg002/sonic_teleop/external/unitree_rl_lab/logs/rsl_rl/unitree_g1_29dof_lower15_velocity/2026-07-15_15-20-42 \
  -name 'model_*.pt' | sort -V | tail -1
```

## IsaacSim에서 keyboard command로 render/play

학습을 끄지 않고 최신 checkpoint만 확인할 수 있다. 다만 학습과 IsaacSim play를 동시에 돌리면 GPU/VRAM을 같이 쓰므로 학습 속도는 느려질 수 있다.

실행:

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate isaaclab_unitree

cd /home/namtg002/sonic_teleop
./scripts/run_unitree_lower15_keyboard_play.sh \
  --load_run 2026-07-15_15-20-42 \
  --checkpoint model_10400.pt
```

진짜 최신 checkpoint를 자동으로 잡게 하려면 checkpoint를 생략한다.

```bash
./scripts/run_unitree_lower15_keyboard_play.sh \
  --load_run 2026-07-15_15-20-42
```

## Keyboard 조작

터미널에 focus를 둔 상태에서:

```text
w / s      vx 전후 속도 증가/감소
a / d      vy 좌우 속도 증가/감소
q / e      wz yaw 회전 속도 증가/감소
space / x  command zero, 정지
Ctrl+C     종료
```

Play 기본 clamp:

```text
vx: -0.5 ~ +1.0 m/s
vy: -0.3 ~ +0.3 m/s
wz: -0.5 ~ +0.5 rad/s
```

## 고정 상체 pose로 비교하기

기본 play는 학습처럼 랜덤 상체 pose를 사용한다.

특정 pose로 고정해서 비교하고 싶으면:

```bash
./scripts/run_unitree_lower15_keyboard_play.sh \
  --load_run 2026-07-15_15-20-42 \
  --checkpoint model_10400.pt \
  --upper-pose forward
```

가능한 값:

```text
default
down
forward
left-forward
right-forward
random
```

## 이전 policy 백업

새로 학습하기 전에 이전 policy는 아래에 백업해두었다.

```text
/home/namtg002/sonic_teleop/checkpoints/unitree_lower15/lower15_pre_fresh_yaw0p5_model_35200_20260715.pt
```

## 현재 해석

이번 학습은 이전과 다르게 `vx`, `vy`, `wz`가 동시에 full range에서 샘플링된다. 따라서 단순히 전진, 단순히 제자리 회전만 보는 것이 아니라, 전진하면서 회전하거나 횡방향 이동하면서 회전하는 조합도 정책이 경험한다.

이 구조가 이후 상체 GMR teleop과 결합될 때 기대하는 형태는 다음이다.

- 하체 + 허리 15DoF policy가 base velocity를 담당
- 상체 14DoF는 별도 teleop/GMR/IK 계열에서 담당
- 하체 policy는 다양한 static upper pose에서 버티고 이동하도록 사전 학습됨

