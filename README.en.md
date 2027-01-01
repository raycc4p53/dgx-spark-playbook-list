# DGX Spark Playbook Index

[中文](README.md) | **English**

Every official NVIDIA DGX Spark playbook in one searchable Excel file, with links to the folders that actually contain the code.

NVIDIA publishes its DGX Spark tutorials, called *playbooks*, on its website and on GitHub. The website shows fewer than half of them, and the GitHub repo can be hard to navigate: the same playbook often has two or three folders, and many contain nothing but a README. This project puts everything in one list and sorts it into six groups.

- Video (in Chinese, with English subtitles): coming soon
- Blog post (in Chinese): coming soon

## Get the list

**[Download the Excel file](playbook_folders_en_2027-01-01.xlsx)**. No coding required.

| Sheet | What's inside |
|---|---|
| Overview | Playbook counts for the website and GitHub |
| Groups | Playbook counts for each of the six groups |
| Website | Playbooks on NVIDIA's website, with difficulty levels and estimated times |
| Folders | Every playbook folder on GitHub |
| Topics | The complete list, with a recommended folder for each topic |

**Looking for something other than generative AI?** On the Topics sheet, filter the `GenAI` column to "No".

## Key numbers

As of January 1, 2027:

| | Playbooks | GenAI | Non-GenAI |
|---|---|---|---|
| Website and GitHub | 29 | 23 | 6 |
| GitHub only | 43 | 27 | 16 |
| **Total** | **72** | **50** | **22** |

By group:

| Group | On the website | On GitHub | Non-GenAI (GitHub) |
|---|---|---|---|
| Running and chatting with models | 9 | 15 | 0 |
| AI agents and coding | 6 | 14 | 0 |
| Training and fine-tuning | 5 | 11 | 1 |
| Images, video, and vision | 2 | 9 | 0 |
| Data analysis and scientific computing | 2 | 10 | 9 |
| Setup and networking | 5 | 13 | 12 |

> **Can't find the code?** For 23 topics, the link in NVIDIA's main README leads to a folder with only a README, while the other files are in a different folder. Check the "Recommended folder" column on the Topics sheet.

## Update the list yourself

NVIDIA updates the playbooks often. To get the latest list, run the notebook on any computer with internet access and Python 3.9 or later. You don't need a DGX Spark, a GPU, or a GitHub account.

1. Download [`playbook_folders_summary_en.ipynb`](playbook_folders_summary_en.ipynb) and open it in Jupyter or VS Code.
2. Run all cells. This takes about 22 seconds the first time and about 14 seconds after that.
3. Open the new `playbook_folders_en_DATE.xlsx` file, saved in the same folder as the notebook. A CSV version is saved too.

If you run into problems, see the Troubleshooting section at the end of the notebook.

## Good to know

- The six groups and the GenAI labels are **our own judgment**, not NVIDIA's. NVIDIA's website uses eight categories of its own.
- The notebook only reads public pages. It never downloads or runs code from the playbooks.
- A redesign of NVIDIA's website could break the notebook.
- The code was written with the help of Claude Code (Anthropic).
- This is an independent project and is not affiliated with NVIDIA.

Spotted a mistake or a missing playbook? Please open an issue.

## License

The code is available under the [MIT License](LICENSE).

Playbook titles and summaries are NVIDIA's own text and are not covered by this license. Sources: [NVIDIA/dgx-spark-playbooks](https://github.com/NVIDIA/dgx-spark-playbooks) and [build.nvidia.com/spark](https://build.nvidia.com/spark).

---

Created by 電腦玩咖 (it4fun)
