# 実行方法
まず、ターミナルを2つ用意し、以下のコマンドを実行する。
## ターミナル1
`source /opt/ros/<distro>/setup.bash`<br>
`colcon build`<br>
`source install/setup.bash`<br>
`ros2 run hello talker`
## ターミナル2
`source /opt/ros/<distro>/setup.bash`<br>
`colcon build`<br>
`source install/setup.bash`<br>
`ros2 run hello listener`<br>
※nucleoと接続する必要があり、接続しなければ実行されないようになっている。
