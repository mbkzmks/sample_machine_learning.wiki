環境設定  
mac
```
pyenv -v
brew install pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
pyenv install --list
pyenv install anaconda3-5.2.0
pyenv versions
pyenv global anaconda3-5.2.0
python --version

conda activate
conda info -e
```

1. Numpy  
 import numpy as np  
* 多次元配列  
`arr = np.asarray([1,2,3])`

* scikit-learn  
https://spjai.com/neural-network-parameter/  
```
clf_sk = MLPClassifier(hidden_layer_sizes=(10,10,10),
                       activation='relu',           # 活性化関数
                       solver='sgd',                # 確率的勾配効果法
                       alpha=1e-10,                 # 正則化係数1e-10⇒正則化入れない
                       batch_size=batch_size,       # バッチサイズ
                       learning_rate='constant',    # 学習率を学習途中で変更しない
                       learning_rate_init=mu,       # 学習率
                       momentum=0.0,                # モメンタム入れない
                       max_iter=epochs,             # 総エポック数
                       shuffle=False,               # エポック毎にデータをシャッフルしない
                       random_state=8,              # 乱数シード
                       tol=-1,                      # tol=-1でmax_iterまでループを回す。best_loss>loss-tolが2回続くと自動的にループが終了するので。
                       verbose=False)               # Lossの履歴をprintしない。
```