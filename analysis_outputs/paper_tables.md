### Table 1: Descriptive Statistics by Use Case x Phrase (ms)

| Use case | Phrase | Metric | n | Mean | SD | Median | Q1 | Q3 | IQR | Shapiro_W | Shapiro_p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Text-to-Text | Short | STT | 30 | 381.2 | 169.1 | 342.5 | 269.8 | 508.0 | 238.2 | 0.956 | 0.241 |
| Text-to-Text | Short | LLM | 30 | 3136.0 | 2755.8 | 2198.2 | 1728.2 | 3530.7 | 1802.4 | 0.571 | <0.001 |
| Text-to-Text | Short | TTS | 30 | 1385.3 | 257.9 | 1346.5 | 1238.5 | 1518.8 | 280.2 | 0.973 | 0.632 |
| Text-to-Text | Short | TOTAL | 30 | 4902.6 | 2914.5 | 3926.7 | 3545.0 | 5366.4 | 1821.4 | 0.594 | <0.001 |
| Audio-to-Text | Short | STT | 30 | 332.6 | 14.5 | 333.7 | 323.4 | 341.0 | 17.6 | 0.908 | 0.013 |
| Audio-to-Text | Short | LLM | 30 | 1696.3 | 1344.2 | 1058.3 | 1000.8 | 1720.7 | 719.9 | 0.592 | <0.001 |
| Audio-to-Text | Short | TTS | 30 | 1553.2 | 361.8 | 1449.0 | 1305.8 | 1786.0 | 480.2 | 0.913 | 0.018 |
| Audio-to-Text | Short | TOTAL | 30 | 3582.1 | 1378.0 | 3193.4 | 2748.0 | 3471.0 | 723.0 | 0.707 | <0.001 |
| Text-to-Audio | Short | STT | 30 | 218.0 | 183.9 | 181.0 | 84.2 | 309.2 | 225.0 | 0.851 | <0.001 |
| Text-to-Audio | Short | LLM | 30 | 2303.6 | 2204.9 | 1201.4 | 1077.9 | 2529.0 | 1451.1 | 0.637 | <0.001 |
| Text-to-Audio | Short | TTS | 30 | 159.3 | 39.1 | 173.9 | 120.4 | 187.2 | 66.9 | 0.919 | 0.025 |
| Text-to-Audio | Short | TOTAL | 30 | 2680.9 | 2250.3 | 1629.4 | 1431.8 | 2930.4 | 1498.6 | 0.667 | <0.001 |
| Audio-to-Audio | Short | STT | 30 | 310.5 | 87.3 | 297.0 | 224.6 | 385.1 | 160.6 | 0.839 | <0.001 |
| Audio-to-Audio | Short | LLM | 30 | 1947.6 | 1362.4 | 1700.5 | 1072.5 | 1938.2 | 865.7 | 0.672 | <0.001 |
| Audio-to-Audio | Short | TTS | 30 | 133.3 | 28.2 | 139.1 | 109.3 | 149.0 | 39.7 | 0.968 | 0.499 |
| Audio-to-Audio | Short | TOTAL | 30 | 2391.4 | 1367.1 | 2107.7 | 1551.9 | 2349.2 | 797.3 | 0.660 | <0.001 |
| Text-to-Text | Long | STT | 20 | 339.4 | 139.2 | 348.5 | 242.5 | 444.8 | 202.2 | 0.973 | 0.811 |
| Text-to-Text | Long | LLM | 20 | 2466.9 | 1781.3 | 1798.4 | 1617.9 | 2298.9 | 681.0 | 0.537 | <0.001 |
| Text-to-Text | Long | TTS | 20 | 2992.9 | 766.7 | 3031.0 | 2676.2 | 3262.2 | 586.0 | 0.954 | 0.424 |
| Text-to-Text | Long | TOTAL | 20 | 5799.3 | 1989.5 | 5308.2 | 4913.2 | 5851.1 | 937.9 | 0.645 | <0.001 |
| Audio-to-Text | Long | STT | 20 | 713.5 | 21.3 | 705.4 | 699.9 | 728.8 | 28.9 | 0.946 | 0.307 |
| Audio-to-Text | Long | LLM | 20 | 2147.0 | 1726.6 | 1587.0 | 1183.3 | 2006.1 | 822.8 | 0.634 | <0.001 |
| Audio-to-Text | Long | TTS | 20 | 3206.2 | 715.9 | 3107.5 | 2742.0 | 3725.2 | 983.2 | 0.961 | 0.569 |
| Audio-to-Text | Long | TOTAL | 20 | 6066.7 | 1744.3 | 5826.4 | 4946.5 | 6059.8 | 1113.3 | 0.802 | <0.001 |
| Text-to-Audio | Long | STT | 20 | 242.3 | 168.7 | 229.0 | 113.0 | 299.2 | 186.2 | 0.907 | 0.057 |
| Text-to-Audio | Long | LLM | 20 | 1791.0 | 1250.0 | 1224.5 | 1085.1 | 1861.6 | 776.5 | 0.651 | <0.001 |
| Text-to-Audio | Long | TTS | 20 | 389.8 | 82.2 | 402.7 | 365.3 | 438.1 | 72.8 | 0.888 | 0.024 |
| Text-to-Audio | Long | TOTAL | 20 | 2423.2 | 1342.1 | 2033.6 | 1714.0 | 2496.4 | 782.3 | 0.659 | <0.001 |
| Audio-to-Audio | Long | STT | 20 | 583.9 | 93.5 | 565.0 | 497.4 | 673.5 | 176.1 | 0.846 | 0.005 |
| Audio-to-Audio | Long | LLM | 20 | 1782.8 | 957.7 | 1735.5 | 1166.4 | 1977.7 | 811.3 | 0.669 | <0.001 |
| Audio-to-Audio | Long | TTS | 20 | 340.9 | 74.4 | 335.3 | 280.8 | 402.7 | 121.9 | 0.916 | 0.082 |
| Audio-to-Audio | Long | TOTAL | 20 | 2707.6 | 1005.5 | 2470.8 | 2099.2 | 2923.6 | 824.4 | 0.673 | <0.001 |

### Table 2: Descriptive Statistics by Provider Type x Phrase (ms)

| Stage | Provider | Phrase | n | Mean | SD | Median | Q1 | Q3 | IQR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| STT | Local | Short | 60 | 321.5 | 63.1 | 332.6 | 291.8 | 352.5 | 60.8 |
| STT | Local | Long | 40 | 648.7 | 93.7 | 693.9 | 584.6 | 708.3 | 123.7 |
| STT | Cloud | Short | 60 | 299.6 | 193.5 | 285.5 | 166.0 | 400.0 | 234.0 |
| STT | Cloud | Long | 40 | 290.9 | 160.4 | 271.5 | 196.2 | 385.2 | 189.0 |
| TTS | Local | Short | 60 | 146.3 | 36.2 | 143.6 | 114.9 | 177.7 | 62.8 |
| TTS | Local | Long | 40 | 365.4 | 81.3 | 384.9 | 294.1 | 430.9 | 136.7 |
| TTS | Cloud | Short | 60 | 1469.3 | 322.8 | 1406.5 | 1244.0 | 1611.8 | 367.8 |
| TTS | Cloud | Long | 40 | 3099.5 | 740.1 | 3090.0 | 2704.5 | 3587.5 | 883.0 |

### Table 3: Kruskal-Wallis Tests by Phrase

| Phrase | Metric | H | p_value | Epsilon_Squared | Significant |
| --- | --- | --- | --- | --- | --- |
| Short | TOTAL | 45.244 | <0.001 | 0.380 | True |
| Short | STT | 19.856 | <0.001 | 0.167 | True |
| Short | LLM | 23.058 | <0.001 | 0.194 | True |
| Short | TTS | 91.674 | <0.001 | 0.770 | True |
| Long | TOTAL | 49.863 | <0.001 | 0.631 | True |
| Long | STT | 57.251 | <0.001 | 0.725 | True |
| Long | LLM | 8.062 | 0.045 | 0.102 | True |
| Long | TTS | 60.702 | <0.001 | 0.768 | True |

### Table 4: Pairwise Mann-Whitney U Tests (Bonferroni Adjusted)

| Phrase | Metric | Group_A | Group_B | U | p_raw | p_adj | Rank_Biserial_r | Significant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short | TOTAL | Text-to-Text | Audio-to-Text | 685.000 | <0.001 | 0.003 | 0.522 | True |
| Short | TOTAL | Text-to-Text | Text-to-Audio | 735.000 | <0.001 | <0.001 | 0.633 | True |
| Short | TOTAL | Text-to-Text | Audio-to-Audio | 814.000 | <0.001 | <0.001 | 0.809 | True |
| Short | TOTAL | Audio-to-Text | Text-to-Audio | 693.000 | <0.001 | 0.002 | 0.540 | True |
| Short | TOTAL | Audio-to-Text | Audio-to-Audio | 780.000 | <0.001 | <0.001 | 0.733 | True |
| Short | TOTAL | Text-to-Audio | Audio-to-Audio | 365.000 | 0.212 | 1.000 | -0.189 | False |
| Short | STT | Text-to-Text | Audio-to-Text | 469.000 | 0.784 | 1.000 | 0.042 | False |
| Short | STT | Text-to-Text | Text-to-Audio | 700.500 | <0.001 | 0.001 | 0.557 | True |
| Short | STT | Text-to-Text | Audio-to-Audio | 549.000 | 0.145 | 0.872 | 0.220 | False |
| Short | STT | Audio-to-Text | Text-to-Audio | 700.000 | <0.001 | 0.001 | 0.556 | True |
| Short | STT | Audio-to-Text | Audio-to-Audio | 482.000 | 0.641 | 1.000 | 0.071 | False |
| Short | STT | Text-to-Audio | Audio-to-Audio | 237.000 | 0.002 | 0.010 | -0.473 | True |
| Short | LLM | Text-to-Text | Audio-to-Text | 745.000 | <0.001 | <0.001 | 0.656 | True |
| Short | LLM | Text-to-Text | Text-to-Audio | 653.000 | 0.003 | 0.017 | 0.451 | True |
| Short | LLM | Text-to-Text | Audio-to-Audio | 682.000 | <0.001 | 0.004 | 0.516 | True |
| Short | LLM | Audio-to-Text | Text-to-Audio | 341.000 | 0.109 | 0.652 | -0.242 | False |
| Short | LLM | Audio-to-Text | Audio-to-Audio | 321.000 | 0.057 | 0.345 | -0.287 | False |
| Short | LLM | Text-to-Audio | Audio-to-Audio | 428.000 | 0.751 | 1.000 | -0.049 | False |
| Short | TTS | Text-to-Text | Audio-to-Text | 338.000 | 0.099 | 0.595 | -0.249 | False |
| Short | TTS | Text-to-Text | Text-to-Audio | 900.000 | <0.001 | <0.001 | 1.000 | True |
| Short | TTS | Text-to-Text | Audio-to-Audio | 900.000 | <0.001 | <0.001 | 1.000 | True |
| Short | TTS | Audio-to-Text | Text-to-Audio | 900.000 | <0.001 | <0.001 | 1.000 | True |
| Short | TTS | Audio-to-Text | Audio-to-Audio | 900.000 | <0.001 | <0.001 | 1.000 | True |
| Short | TTS | Text-to-Audio | Audio-to-Audio | 627.000 | 0.009 | 0.054 | 0.393 | False |
| Long | TOTAL | Text-to-Text | Audio-to-Text | 169.000 | 0.409 | 1.000 | -0.155 | False |
| Long | TOTAL | Text-to-Text | Text-to-Audio | 378.000 | <0.001 | <0.001 | 0.890 | True |
| Long | TOTAL | Text-to-Text | Audio-to-Audio | 382.000 | <0.001 | <0.001 | 0.910 | True |
| Long | TOTAL | Audio-to-Text | Text-to-Audio | 380.000 | <0.001 | <0.001 | 0.900 | True |
| Long | TOTAL | Audio-to-Text | Audio-to-Audio | 384.000 | <0.001 | <0.001 | 0.920 | True |
| Long | TOTAL | Text-to-Audio | Audio-to-Audio | 118.000 | 0.027 | 0.165 | -0.410 | False |
| Long | STT | Text-to-Text | Audio-to-Text | 0.000 | <0.001 | <0.001 | -1.000 | True |
| Long | STT | Text-to-Text | Text-to-Audio | 281.000 | 0.029 | 0.177 | 0.405 | False |
| Long | STT | Text-to-Text | Audio-to-Audio | 36.000 | <0.001 | <0.001 | -0.820 | True |
| Long | STT | Audio-to-Text | Text-to-Audio | 382.000 | <0.001 | <0.001 | 0.910 | True |
| Long | STT | Audio-to-Text | Audio-to-Audio | 379.000 | <0.001 | <0.001 | 0.895 | True |
| Long | STT | Text-to-Audio | Audio-to-Audio | 20.000 | <0.001 | <0.001 | -0.900 | True |
| Long | LLM | Text-to-Text | Audio-to-Text | 275.000 | 0.044 | 0.263 | 0.375 | False |
| Long | LLM | Text-to-Text | Text-to-Audio | 286.000 | 0.021 | 0.124 | 0.430 | False |
| Long | LLM | Text-to-Text | Audio-to-Audio | 272.000 | 0.053 | 0.319 | 0.360 | False |
| Long | LLM | Audio-to-Text | Text-to-Audio | 247.000 | 0.208 | 1.000 | 0.235 | False |
| Long | LLM | Audio-to-Text | Audio-to-Audio | 209.000 | 0.818 | 1.000 | 0.045 | False |
| Long | LLM | Text-to-Audio | Audio-to-Audio | 157.000 | 0.250 | 1.000 | -0.215 | False |
| Long | TTS | Text-to-Text | Audio-to-Text | 165.000 | 0.351 | 1.000 | -0.175 | False |
| Long | TTS | Text-to-Text | Text-to-Audio | 400.000 | <0.001 | <0.001 | 1.000 | True |
| Long | TTS | Text-to-Text | Audio-to-Audio | 400.000 | <0.001 | <0.001 | 1.000 | True |
| Long | TTS | Audio-to-Text | Text-to-Audio | 400.000 | <0.001 | <0.001 | 1.000 | True |
| Long | TTS | Audio-to-Text | Audio-to-Audio | 400.000 | <0.001 | <0.001 | 1.000 | True |
| Long | TTS | Text-to-Audio | Audio-to-Audio | 281.000 | 0.029 | 0.177 | 0.405 | False |

### Table 5: Direct Provider Type Comparison (Mann-Whitney U, ms)

| Phrase | Metric | Provider_A | Provider_B | Median_A | Median_B | Median_Diff | U | p_value | Rank_Biserial_r | Significant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short | STT | Local | Cloud | 332.6 | 285.5 | 47.1 | 2145.000 | 0.071 | 0.192 | False |
| Short | TTS | Local | Cloud | 143.6 | 1406.5 | -1262.9 | 0.000 | <0.001 | -1.000 | True |
| Long | STT | Local | Cloud | 693.9 | 271.5 | 422.4 | 1526.000 | <0.001 | 0.907 | True |
| Long | TTS | Local | Cloud | 384.9 | 3090.0 | -2705.1 | 0.000 | <0.001 | -1.000 | True |

### Table 6: WER by Scenario (Overall)

| Scenario | STT Provider | n | Mean_WER | SD_WER | Median_WER | IQR_WER | Exact_Match_Pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Text-to-Text (Long) | Cloud | 20 | 1.43% | 3.49% | 0.00% | 0.00% | 85.00% |
| Audio-to-Text (Long) | Local | 20 | 0.95% | 2.93% | 0.00% | 0.00% | 90.00% |
| Text-to-Audio (Long) | Cloud | 20 | 0.95% | 2.93% | 0.00% | 0.00% | 90.00% |
| Audio-to-Audio (Long) | Local | 20 | 0.00% | 0.00% | 0.00% | 0.00% | 100.00% |
| Text-to-Text (Short) | Cloud | 30 | 4.00% | 11.02% | 0.00% | 0.00% | 86.67% |
| Audio-to-Text (Short) | Local | 30 | 2.67% | 10.15% | 0.00% | 0.00% | 93.33% |
| Text-to-Audio (Short) | Cloud | 30 | 0.67% | 3.65% | 0.00% | 0.00% | 96.67% |
| Audio-to-Audio (Short) | Local | 30 | 0.00% | 0.00% | 0.00% | 0.00% | 100.00% |

### Table 7: WER by STT Provider Type x Phrase (Overall)

| STT Provider | Phrase | n | Mean_WER | SD_WER | Median_WER | IQR_WER | Exact_Match_Pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Local | Short | 60 | 1.33% | 7.24% | 0.00% | 0.00% | 96.67% |
| Local | Long | 40 | 0.48% | 2.10% | 0.00% | 0.00% | 95.00% |
| Cloud | Short | 60 | 2.33% | 8.31% | 0.00% | 0.00% | 91.67% |
| Cloud | Long | 40 | 1.19% | 3.19% | 0.00% | 0.00% | 87.50% |

### Table 8: WER Provider Type Comparison Cloud vs Local (Overall)

| Phrase | Provider_A | Provider_B | Mean_A | Mean_B | Median_A | Median_B | Median_Diff | U | p_value | Rank_Biserial_r | Significant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short | Cloud | Local | 2.33% | 1.33% | 0.00% | 0.00% | 0.00% | 1887.000 | 0.264 | 0.048 | False |
| Long | Cloud | Local | 1.19% | 0.48% | 0.00% | 0.00% | 0.00% | 860.000 | 0.242 | 0.075 | False |

### Table 9: Distinct Transcriptions with WER > 0

| Scenario | Phrase | STT Provider | IS_LONG_LOG_BUG | USER_TRANSCRIPTION | WER | Count |
| --- | --- | --- | --- | --- | --- | --- |
| Text-to-Text (Long) | Long | Cloud | False | I would like the main dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 2 |
| Text-to-Text (Long) | Long | Cloud | False | I want them in dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 1 |
| Audio-to-Text (Long) | Long | Local | False | I want them in dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 1 |
| Audio-to-Text (Long) | Long | Local | False | I would like the main dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 1 |
| Text-to-Audio (Long) | Long | Cloud | False | I want them in dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 1 |
| Text-to-Audio (Long) | Long | Cloud | False | I would like the main dish but I would like to know firstly if you have a vegetarian option in today's menu. | 9.52% | 1 |
| Text-to-Text (Short) | Short | Cloud | False | I will like a steak. | 20.00% | 2 |
| Text-to-Text (Short) | Short | Cloud | False | I would like to speak. | 40.00% | 2 |
| Audio-to-Text (Short) | Short | Local | False | I would like to speak. | 40.00% | 1 |
| Audio-to-Text (Short) | Short | Local | False | like a steak. | 40.00% | 1 |
| Text-to-Audio (Short) | Short | Cloud | False | I would like a stake | 20.00% | 1 |

### Table 10: WER by Scenario (Filtered - Excluding Long Log Bug)

| Scenario | STT Provider | n | Mean_WER | SD_WER | Median_WER | IQR_WER | Exact_Match_Pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Text-to-Text (Long) | Cloud | 20 | 1.43% | 3.49% | 0.00% | 0.00% | 85.00% |
| Audio-to-Text (Long) | Local | 20 | 0.95% | 2.93% | 0.00% | 0.00% | 90.00% |
| Text-to-Audio (Long) | Cloud | 20 | 0.95% | 2.93% | 0.00% | 0.00% | 90.00% |
| Audio-to-Audio (Long) | Local | 20 | 0.00% | 0.00% | 0.00% | 0.00% | 100.00% |
| Text-to-Text (Short) | Cloud | 30 | 4.00% | 11.02% | 0.00% | 0.00% | 86.67% |
| Audio-to-Text (Short) | Local | 30 | 2.67% | 10.15% | 0.00% | 0.00% | 93.33% |
| Text-to-Audio (Short) | Cloud | 30 | 0.67% | 3.65% | 0.00% | 0.00% | 96.67% |
| Audio-to-Audio (Short) | Local | 30 | 0.00% | 0.00% | 0.00% | 0.00% | 100.00% |

### Table 11: WER by STT Provider Type x Phrase (Filtered - Excluding Long Log Bug)

| STT Provider | Phrase | n | Mean_WER | SD_WER | Median_WER | IQR_WER | Exact_Match_Pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Local | Short | 60 | 1.33% | 7.24% | 0.00% | 0.00% | 96.67% |
| Local | Long | 40 | 0.48% | 2.10% | 0.00% | 0.00% | 95.00% |
| Cloud | Short | 60 | 2.33% | 8.31% | 0.00% | 0.00% | 91.67% |
| Cloud | Long | 40 | 1.19% | 3.19% | 0.00% | 0.00% | 87.50% |

### Table 12: WER Provider Type Comparison Cloud vs Local (Filtered)

| Phrase | Provider_A | Provider_B | Mean_A | Mean_B | Median_A | Median_B | Median_Diff | U | p_value | Rank_Biserial_r | Significant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Short | Cloud | Local | 2.33% | 1.33% | 0.00% | 0.00% | 0.00% | 1887.000 | 0.264 | 0.048 | False |
| Long | Cloud | Local | 1.19% | 0.48% | 0.00% | 0.00% | 0.00% | 860.000 | 0.242 | 0.075 | False |