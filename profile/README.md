# Retico

Retico is an open-source framework for building state-of-the-art incremental processing systems in Python. This set of repositories contains [over 100 modules](https://github.com/retico-team/retico/blob/main/README.md) that you can use to build your own systems.

"Incremental" means that the system processes inputs (e.g., speech recognition) at a fine-grained level, typically word-by-word. Large language models like ChatGPT allow a user to type a full input before submitting it to the chatbot, but when humans speak or write to each other, they produce and comprehend language incrementally, word-by-word. Not all practical systems need to function incrementally, but some would benefit from word-level processing. For example, a recent [NSF-sponsored workshop report](https://www.sciencedirect.com/science/article/pii/S0885230821000620?via%3Dihub) on spoken interaction with robots recommends that systems and modules should work in real-time to enable them to be more natural and responsive. 

Retico is based on the [Incremental Unit](https://journals.uic.edu/ojs/index.php/dad/article/view/10712) model of incremental dialogue processing. You can read about the [basics of incremental processing](https://github.com/retico-team/retico-core/blob/main/docs/basics.md). A typical Retico system is made up of processing modules. For example, a system could be made up of five modules: a speech recognizer, language understander, dialogue manager, natural language generator, and speech synthesizer. An "Incremental Unit" (IU) is a piece of information that passes between them. For example, a speech recognizer recognizes individual words packaged as an IU and outputs them to the language understander which takes in the speech recognition IU and interprets the intent of the user, then sends an IU that contains information about the intent to the dialogue manager, and so on.

Other incremental processing frameworks exist like [InproTK](https://github.com/timobaumann/inprotk) which is written in Java. 

---

## Support

The development of Retico is partially supported by the National Science Foundation, Technische Universität Berlin, and Boise State University

<img src="https://noirlab.edu/public/media/archives/logos/screen/logo245.jpg" width=25% height=100%>&nbsp;<img src="https://www.static.tu.berlin/_assets/2ff76cde2126808ef662c87f1945ad8e/Images/Logos/tu-berlin-logo-long-red.svg" width=25% height=100%>&nbsp;&nbsp;&nbsp;<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/94/Boise_State_University_logo.png/960px-Boise_State_University_logo.png" width=25% height=100%>

---

## Supported Robot Platforms

Retico has bindings for the Furhat Misty II, Digital Dream Labs Cozmo and Vector, Doly and Booster K1 Robot platforms. We are always working to add more. If you have a platform that you would like supported, we can help you make modules to connect your robot platform to Retico.

<img src="https://static.wixstatic.com/media/d181e9_5123443b817c45cab5435a161b3db2b4~mv2.png/v1/crop/x_603,y_0,w_5122,h_4480/fill/w_690,h_559,al_c,q_90,usm_0.66_1.00_0.01,enc_avif,quality_auto/misty-wave2transparent.png" width=15% height=100%>&nbsp;
<img src="https://anki.bot/cdn/shop/products/Cozmo2.0-500x405_5.jpg?v=1658947111" width=5% height=50%>&nbsp;
<img src="https://anki.bot/cdn/shop/products/Vector_Product_LookingRight_1000px.jpg" width=5% height=50%>&nbsp;
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRggJ8aGEBi1lUquEd8dJTFImgeAlPmVDEkCYxWuaSl6g" width=15% height=100%>&nbsp;
<img src="" width=5% height=50%>&nbsp;
<img src="https://i.kickstarter.com/assets/036/769/212/822514de72c639c86faf4e7ef8e7eef0_original.jpg?anim=false" width=5% height=50%>&nbsp;



## Installation

Some of the modules are available on pypi. Minimally, you need the `retico_core` ([documentation](https://retico-core.readthedocs.io/en/latest/)). Individual module repositories have more information about their respective installation requirements. 

To get a quick system up and running, run the following in a new Python environmnt (tested with Python 3.9 - 3.13):

```
pip install git+https://github.com/retico-team/retico-core git+https://github.com/retico-team/retico-googleasr git+https://github.com/retico-team/retico-huggingfacelm git+https://github.com/retico-team/retico-speechbraintts
```
Then download the example [runner.py](https://github.com/retico-team/.github/blob/main/profile/runner.py) file and run `python runner.py`. This sample system is a simple chatbot that uses Retico modules, so ask it a simple question and it should give you an answer!

## Tutorials

The four videos linked below will help you get started understanding the theory behind Incremental Units, how we use Github repos for modules, how to make your own modules and systems, an example system, and how to distribute your modules across a network using ZeroMQ. 

(hold down on ctrl then click one of the links below to open a new tab)

<table>
<tr>
<td> Introduction to Retico </td><td> Getting Started </td><td> Speaking with an LLM </td><td> Retico ZMQ </td>
</tr>
<tr>
      <td><a href="https://www.youtube.com/watch?v=M0ON1O5DSpw">
         <img src="https://img.youtube.com/vi/M0ON1O5DSpw/0.jpg">
      </a></td>
    <td> <a href="https://www.youtube.com/watch?v=R_XjIYbsOAQ">
         <img src="https://img.youtube.com/vi/R_XjIYbsOAQ/0.jpg">
      </a></td>
      <td><a href="https://www.youtube.com/watch?v=kWnS2WU5fHk">
         <img src="https://img.youtube.com/vi/kWnS2WU5fHk/0.jpg">
      </a></td>
      <td> <a href="https://www.youtube.com/watch?v=fC1RIt96dbs">
         <img src="https://img.youtube.com/vi/fC1RIt96dbs/0.jpg">
      </a></td>
</tr>            
</table>

---

## Example Retico Systems

- VQA [github](https://github.com/DavidC001/retico-VQA) (live VQA with multiple camera streams)
- Emotion Tracking [github](https://github.com/zihaurpang/retico-emotion-tracking)
- Language Practice [github](https://github.com/mi-1000/retico-language-practice-network)
- Argumentation Tracking [github](https://github.com/dexterwilliams96/retico-argumentation/tree/main)
- Retico Agent-VQA [github](https://github.com/AnhBui1108/retico-agent-VQA) (a Retico agent that integrates [Huggingface Agents](https://huggingface.co/learn/agents-course/en/unit0/introduction) tools)
- Simple Retico Agent [documentation](https://simple-conversational-retico-agent.readthedocs.io/en/latest/index.html)
- Game of NIM with Misty II Robot with RL [github](https://github.com/bjBSU/nim)
- Robot "Tutor" with Misty II Robot [github](https://github.com/amanaser/Misty-Tutor)
- Compare two Object Recgonition Models [github](https://github.com/porterrigby/HRI-Final-Project)
- Cozmo on CoppelliaSim [github](https://github.com/retico-team/retico-coppelia/blob/main/example/coppelia_runner.py)

---


## Example Runner Script

```python
from retico import *
# imports for other modules


def callback(update_msg):
    for x, ut in update_msg:
        print(f"{ut}: {x.text} ({x.stability}) - {x.final}")


m1 = MicrophoneModule()
m2 = Wav2VecModule()
m3 = TextDispatcherModule()
m4 = GoogleTTSModule("en-US", "en-US-Wavenet-A")
m5 = SpeakerModule()
m6 = CallbackModule(callback)

m1.subscribe(m2)
m2.subscribe(m3)
m3.subscribe(m4)
m4.subscribe(m5)
m2.subscribe(m6)

run(m1)

input()

stop(m1)
```

---


## Monitoring and Logging

Some individual modules have visualization tools. We are currently working on a system-level visualization tool.

There are three options for loggers:

1. The [Platform for Situated Intelligence](https://github.com/microsoft/psi) (psi) is a powerful framework for building complex AI systems, written in C#. Logging to psi is straight-forward using the `retico-zeromq` module.
2. Full Logging of all incremental units can be done direclty with the [Articulab fork of retico](https://github.com/articulab/simple-retico-agent).
3. [Simple logging into a json file](https://github.com/retico-team/retico-simplelogger)

---

## Research with Retico

### The Quality and Usability Lab at Technische Universität Berlin

Michael, T. (2023). [Simulating Conversations for the Prediction of Speech Quality](https://depositonce.tu-berlin.de/items/bd35be30-6add-4712-b763-d31b44f84284). Springer International Publishing AG.

Thilo Michael. 2020. Retico: [An incremental framework for spoken dialogue systems](https://aclanthology.org/2020.sigdial-1.6/). In Proceedings of the 21th Annual Meeting of the Special Interest Group on Discourse and Dialogue, pages 49–52, 1st virtual meeting. Association for Computational Linguistics.

Thilo Michael and Sebastian Möller. 2020. [Simulating Turn-Taking in Conversations with Delayed Transmission](https://aclanthology.org/2020.sigdial-1.20/). In Proceedings of the 21th Annual Meeting of the Special Interest Group on Discourse and Dialogue, pages 157–161, 1st virtual meeting. Association for Computational Linguistics.


### Speech, Language and Interactive Machines Lab at Boise State University

The SLIM Lab maintains many of the module repositories in `retico-team`.

Anna Manaseryan, Anh Bui, Casey Kennington. Looking for Objects and Looking for Help: Robot Gaze Elicits Human Cooperation. In Proceedings of the MINT Workshop, EMLNP 2026.

Manaseryan, Anna, and Casey Kennington. 2026. [Adaptive Emotion Management in Human-Robot Dialogue Using Online Group Relative Policy Optimization](https://aclanthology.org/2026.sigdial-1.41/). In Proceedings of the 27th Annual Meeting of the Special Interest Group on Discourse and Dialogue, 585–96.

Baral, Rista, Bethany Grenz, and Casey Kennington. 2025. [Recognizing and Generating Novel Emotional Behaviors on Two Robotic Platforms](https://ieeexplore.ieee.org/document/11246523). In 2025 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 21503–10. IEEE.

Levandovsky, Enoch, Anna Manaseryan, and Casey Kennington. 2025. [Learning to Speak Like a Child: Reinforcing and Evaluating a Child-Level Generative Language Model](https://aclanthology.org/2025.sigdial-1.30/). In Proceedings of the 26th Annual Meeting of the Special Interest Group on Discourse and Dialogue, 370–82.

Manaseryan, Anna, Porter Rigby, Brooke Matthews, Catherine Henry, Josue Torres-Fonseca, Ryan Whetten, Enoch Levandovsky, and Casey Kennington. 2025. [rrSDS 2.0: Incremental, Modular, Distributed, Multimodal Spoken Dialogue with Robotic Platforms.](https://aclanthology.org/2025.sigdial-1.51/) In Proceedings of the 26th Annual Meeting of the Special Interest Group on Discourse and Dialogue. Avignon, France: Association for Computational Linguistics.

Kennington, Casey, and Catherine Henry. 2025. [Retico: A Framework for Robot/IVA-Ready Spoken Dialogue.](https://dl.acm.org/doi/10.1145/3765766.3765884) In Proceedings of the 13th International Conference on Human-Agent Interaction, 575–76. New York, NY, USA: ACM.

Henry, C., & Kennington, C. (2024). [Unsupervised, Bottom-up Category Discovery for Symbol Grounding with a Curious Robot](https://aclanthology.org/2022.sigdial-1.14/). arXiv preprint arXiv:2404.03092.

Whetten, R., Levandovsky, E., Imtiaz, M. T., & Kennington, C. (2023, August). [Evaluating Automatic Speech Recognition and Natural Language Understanding in an Incremental Setting](https://www.semdial.org/anthology/papers/Z/Z23/Z23-3012/). In Proceedings of the 27th Workshop on the Semantics and Pragmatics of Dialogue (SemDial). Maribor, Slovenia.

Josue Torres-Fonseca, Catherine Henry, and Casey Kennington. 2022. [Symbol and Communicative Grounding through Object Permanence with a Mobile Robot](https://aclanthology.org/2022.sigdial-1.14/). In Proceedings of the 23rd Annual Meeting of the Special Interest Group on Discourse and Dialogue, pages 124–134, Edinburgh, UK. Association for Computational Linguistics.

Imtiaz, M.T., Kennington, C. (2022). [Incremental Unit Networks for Distributed, Symbolic Multimodal Processing and Representation](https://doi.org/10.1007/978-3-031-06018-2_24). In: Duffy, V.G. (eds) Digital Human Modeling and Applications in Health, Safety, Ergonomics and Risk Management. Health, Operations Management, and Design. HCII 2022. Lecture Notes in Computer Science, vol 13320. Springer, Cham.

Casey Kennington, Daniele Moro, Lucas Marchand, Jake Carns, and David McNeill. 2020. [rrSDS: Towards a Robot-ready Spoken Dialogue System](https://aclanthology.org/2020.sigdial-1.17/). In Proceedings of the 21th Annual Meeting of the Special Interest Group on Discourse and Dialogue, pages 132–135, 1st virtual meeting. Association for Computational Linguistics.

### Peerbots

Saad Elberleidy, Ross Mead, Casey Kennington. [Vizij × Retico: A Reference Implementation for Driving Expressive Rendered Faces from Incremental Human-Robot Dialogue](https://openreview.net/pdf?id=Wo2n3RaZ8c). In Proceedings of the Human-robot Dialogue Workshop, IROS 2026.

### Graduate School of Informatics, Kyoto University

Zi Haur Pang, Casey Kennington, and Tatsuya Kawahara. [Closing the Affective Loop: Multimodal Speaker–Listener Emotion-Dynamics-Aware Empathetic Social Robots](https://arxiv.org/abs/2608.16686). In Proceedings of 2026 Asia Pacific Signal and Information Processing Association Annual Summit and Conference (APSIPA ASC).

### Articulab at Carnegie Mellon University & Almanach Team at Inria Paris

Simple Retico Agent [documentation](https://simple-conversational-retico-agent.readthedocs.io/en/latest/index.html)

---

## Citation

```
@inproceedings{michael-2020-retico,
    title = "Retico: An incremental framework for spoken dialogue systems",
    author = "Michael, Thilo",
    booktitle = "Proceedings of the 21th Annual Meeting of the Special Interest Group on Discourse and Dialogue",
    month = jul,
    year = "2020",
    address = "1st virtual meeting",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2020.sigdial-1.6",
    doi = "10.18653/v1/2020.sigdial-1.6",
    pages = "49--52"
}
```
If you use any of the multiomdal modules (vision, robots, etc.) please also cite this paper:
```
@inproceedings{manaseryan-etal-2025-rrsds,
    title = "rr{SDS} 2.0: Incremental, Modular, Distributed, Multimodal Spoken Dialogue with Robotic Platforms",
    author = "Manaseryan, Anna  and
      Rigby, Porter  and
      Matthews, Brooke  and
      Henry, Catherine  and
      Torres-Fonseca, Josue  and
      Whetten, Ryan  and
      Levandovsky, Enoch  and
      Kennington, Casey",
    editor = "B{\'e}chet, Fr{\'e}d{\'e}ric  and
      Lef{\`e}vre, Fabrice  and
      Asher, Nicholas  and
      Kim, Seokhwan  and
      Merlin, Teva",
    booktitle = "Proceedings of the 26th Annual Meeting of the Special Interest Group on Discourse and Dialogue",
    month = aug,
    year = "2025",
    address = "Avignon, France",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.sigdial-1.51/",
    pages = "637--640",
    abstract = "This demo will showcase updates made to the `robot-ready spoken dialogue system' built on the Retico framework. Updates include new modules, logging and real-time monitoring tools, integrations with the Coppelia Sim virtual robot platfrom, integrations with a benchmark, improved documentation, and pypi environment usage."
}
```

