## Hail Mary
### 問題文
```
Dr. Ryland Grace is in a tough spot! He has been tasked with performing an experiment on some "taumoeba" (Amoebas collected in the Tau Ceti system). He needs to try to breed them to meet certain biological parameters to ensure their survival when they return to Earth. See if you can help guide the experiments to find the optimal genetic code needed and you will be rewarded!

nc chal.sunshinectf.games 25201
```
### 解き方
1. Geminiに問題文とncの実行結果を送るとソルバを作ってくれた

```py

import socket
import json
import random
import numpy as np
import sys

# --- サーバー情報 ---
HOST = "chal.sunshinectf.games"
PORT = 25201

# --- GAパラメータ ---
POPULATION_SIZE = 100  # 集団の個体数
GENE_LENGTH = 10       # 遺伝子の長さ（floatの数）
GENERATIONS = 100      # 最大世代数
TARGET_FITNESS = 95.0  # 目標適応度（生存率）

ELITE_RATE = 0.2       # 次世代にそのまま残すエリートの割合
MUTATION_RATE = 0.05   # 各遺伝子が突然変異を起こす確率
MUTATION_STRENGTH = 0.3 # 突然変異の変化の大きさ

def solve():
    """
    遺伝的アルゴリズムを実行して問題を解決するメイン関数
    """
    # サーバーに接続
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((HOST, PORT))
    
    # Welcomeメッセージを受信して表示
    welcome_msg = s.recv(4096).decode()
    print(welcome_msg)
    
    # 1. 初期集団をランダムに生成
    population = np.random.rand(POPULATION_SIZE, GENE_LENGTH)
    
    # 世代ループを開始
    for gen in range(GENERATIONS):
        print(f"[*] --- Generation {gen + 1}/{GENERATIONS} ---")
        
        # サーバーに送信するペイロードを作成
        payload = json.dumps({"samples": population.tolist()}) + "\n"
        s.sendall(payload.encode())
        
        # サーバーからの評価結果を受信
        response_buffer = ""
        while not response_buffer.endswith("}\n"):
            response_buffer += s.recv(1024).decode()
        
        # 評価結果をJSONとしてパース
        try:
            # 応答にテキストメッセージが含まれる場合を考慮し、JSON部分のみを抽出
            json_str = response_buffer[response_buffer.find('{'):]
            evaluation = json.loads(json_str)
        except json.JSONDecodeError:
            print("[!] Failed to parse JSON response from server.")
            print(f"    Received: {response_buffer}")
            break
            
        avg_fitness = evaluation.get('average', 0)
        scores = np.array(evaluation.get('scores', [0]*POPULATION_SIZE))
        
        print(f"    Average Survival Rate: {avg_fitness:.4f}%")
        print(f"    Max Survival Rate:     {np.max(scores):.4f}%")
        
        # 2. 終了条件をチェック
        if avg_fitness >= TARGET_FITNESS:
            print("\n[+] Target survival rate reached!")
            # フラグなど、追加のメッセージを受信
            final_response = s.recv(4096).decode()
            print("\n" + "="*50)
            print("FLAG: ", final_response.strip())
            print("="*50 + "\n")
            break
            
        # 3. 選択 (エリート選択)
        # スコアの高い順に個体のインデックスを取得
        elite_indices = np.argsort(scores)[::-1]
        
        # 次世代の集団を準備
        next_population = []
        
        # エリート個体をそのまま次世代に追加
        elite_count = int(POPULATION_SIZE * ELITE_RATE)
        for i in range(elite_count):
            elite_index = elite_indices[i]
            next_population.append(population[elite_index])
            
        # 4. 交叉 & 5. 突然変異
        while len(next_population) < POPULATION_SIZE:
            # 親をエリートの中からランダムに2体選択
            parent1_idx, parent2_idx = np.random.choice(elite_indices[:elite_count], 2, replace=False)
            parent1 = population[parent1_idx]
            parent2 = population[parent2_idx]
            
            # 交叉 (一点交叉)
            crossover_point = random.randint(1, GENE_LENGTH - 1)
            child = np.concatenate([parent1[:crossover_point], parent2[crossover_point:]])
            
            # 突然変異
            if random.random() < MUTATION_RATE:
                mutation_point = random.randint(0, GENE_LENGTH - 1)
                # 既存の値にランダムな値を加減算
                change = (random.random() - 0.5) * MUTATION_STRENGTH
                child[mutation_point] += change
                # 値を0.0-1.0の範囲に収める
                child[mutation_point] = np.clip(child[mutation_point], 0.0, 1.0)
                
            next_population.append(child)
            
        population = np.array(next_population)
    else:
        print("\n[-] Max generations reached without finding the solution.")
        
    # 接続を閉じる
    s.close()

if __name__ == "__main__":
    solve()

```

2. そのまま実行するとフラグが得られた
```bash
% python solve_scripting.py 

Welcome to the NASA Evolutionary Biology Lab! We are running tests on genetically modified taumoeba to try to optimize their survivability rating in alien atmospheres. You have 100 generations to attempt to reach an average of 95.0% that survive. Submit populations of 100 gene samples, each 10 floats (0-1) in JSON format.
          
Example: {"samples":[[0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0]....]}
          
Good luck! The survival of Earth depends on your science!


[*] --- Generation 1/100 ---
    Average Survival Rate: 0.7959%
    Max Survival Rate:     0.9436%
[*] --- Generation 2/100 ---
    Average Survival Rate: 0.9030%
    Max Survival Rate:     0.9565%
[*] --- Generation 3/100 ---
    Average Survival Rate: 0.9426%
    Max Survival Rate:     0.9636%
[*] --- Generation 4/100 ---
[!] Failed to parse JSON response from server.
    Received: Success! Earth has been saved! Here is your flag: sun{wh4t_4_gr34t_pr0j3ct}

```