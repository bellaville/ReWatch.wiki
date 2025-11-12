# Web App API Reference

Below will be the relevant JSON endpoints for the Web App. 

<details>
<summary>EMOTICONS Wiki</summary>
🩺 will expect a JWT cookie called session that is obtained from logging in as a clinician

⌚ will expect a cookie called session that is a static value in the environment of the watch app

If these expectations are not met, a `401 Unauthorized` error will be thrown
</details>

## 1. Auth Endpoints

### 1.1 `/api/signup`

__Expects:__
- `clinician`:
    - `firstName` (str): First name of the clinician
    - `lastName` (str): Last name of the clinician
- `email` (str): Email for the account
- `password` (str): Account password

__Returns__
- 🍪 `auth` (str): JWT cookie for successful login (on success only)
- `success` (bool): Status of account creation

### 1.2 `/api/signin`

__Expects:__
- `email` (str): Email for the account
- `password` (str): Account password

__Returns__
- 🍪 `auth` (str): JWT cookie for successful login (on success only)
- `success` (bool): Status of account login


### 1.3 🩺 `/api/valid`

__Expects:__

__Returns__
- `validity` (bool): Whether or not JWT is valid

## 2. Running Experiment Endpoints

### 2.1 🩺 `/api/experiment/add`

__Expects:__
- `patient`:
    - `firstName` (str): First name of the patient
    - `lastName` (str): Last name of the patient
    - `age` (int): Age in years of the patient
    - `height` (int): Height of the patient rounded to the nearest cm
    - `weight` (int): Weight of the patient rounded to the nearest lb
    - `gender` (enum: {MALE, FEMALE, NONBINARY}): Gender of the patient

__Returns__
- `experimentID` (int): Unique, newly created experiment ID

### 2.2 ⌚ `/api/experiment/{experimentID}/verify`

__Expects:__
N/A

__Returns__
- `status` (bool): Whether experiment exists or not

### 2.3 ⌚ `/api/experiment/{experimentID}/progress`

__Expects:__
N/A

__Returns__
- `progress` (ENUM): Current state of the experiment (should be just beginning)

### 2.4 🩺 `/api/experiment/{experimentID}/next`

__Description:__
When the clinician progresses the state of the experiment into the next state. See diagram 1.1 for the sequence of states

__Expects:__
N/A

__Returns__
- `progress` (ENUM): Current state of the experiment

## 3. Data Endpoints

### 3.1 ⌚ `/api/experiment/{experimentID}/status`

__Description:__
This should be checked every second by the watch from the time the watch joins the experiment to when it's complete. The returned state indicates the current state of the project as seen in the state diagram.

__Expects:__
N/A

__Returns__
- `state` (ENUM: {STARTED, GAIT, GAITCOMPLETE, MEMORY, COMPLETE}): Current state of the experiment

### 3.2 ⌚ `/api/experiment/{experimentID}/{state}/upload`

__Params:__
- `state`: Current state of the test, as seen in state diagram

__Expects:__
- `data` (Array):
    - Entry (JSON Object):
        - `timestamp` (int): Timestamp in ms
        - `accel_mesurements`:
            - `x` (float): Measurement of x acceleration in Gs
            - `y` (float): Measurement of y acceleration in Gs
            - `z` (float): Measurement of z acceleration in Gs

__Returns__
- `success` (bool): Whether data is received or not