**TACT&AllSee** file name is in this form: a_b_c.txt, where 'a' represents gesture id, between 'gesture1' and 'gesture6'; 'b' represents scene id, between 's1' and 's5'; 'c' represents instance id. Gesture: gesture1: Push and Pull; gesture2: Draw a Circle; gesture3: Throw; gesture4: Slide; gesture5: Sweep; gesture6: Draw Zigzag; Scene: We changed the location where the gestures were performed ( S1, S2, S3 ) and added chairs in different positions to mimic multi-path ( S4, S5 ) when the gestures were peformed at location S1.


文件格式（每行以制表符分隔，通常 6 个字段，最后一列包含两个子值，用空格分隔）：
['wave','rssi','phase','idx','antenna','ts_int','ts_float']
第一列：波形幅值／能量（wave），浮点数，范围约 1.3–6（示例中常见）。
第二列：RSSI（以 dBm 计），负值（例如 -44 到 -55 等），整值或带小数（示例中为 -48、-53.5 等）。
第三列：相位（phase），以度为单位（可能为“展开后的相位”），可为负或超过 ±360（示例有 -383.25、227、213.1875 等）；带小数（常见分辨率为 0.1875）。
第四列：行内样本索引（sequence index），从 0 开始递增（0,1,2,...）。
第五列：天线/端口/读取器通道 ID（字符串形式，带前导 0，如 0001、0002、0003、0006 等）。
第六列（由两个子项组成）：
子项 A：原始时间戳或帧标识（整数序列，如 085409242、104003741 等），可能为读秒+毫秒组合或设备的时间戳计数。
子项 B：单调递增的浮点时间（秒，带小数，像 0.9565616、1.09713918823999 等），应为相对时间或归一化时间戳（便于时间轴对齐）。