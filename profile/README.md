👋 Hi, we are the **[Humanoid Intelligence](https://humanoidintelligence.github.io)** team of the **[OpenMOSS](https://openmoss.ai)** group led by **[Prof. Xipeng Qiu](https://xpqiu.github.io/en.html)**, jointly supported by **[Shanghai Innovation Institute](https://www.sii.edu.cn)** and **[Fudan University](https://www.fudan.edu.cn/en)**. We:

- nurture humanoid robots toward general intelligence, and into every home,
- develop and scale cognitive-science-inspired humanoid foundation models and agents,
- build open infrastructure for the community.

## hiAgent

hiAgent is our open, modular software stack for agentic robots: each layer puts the mainstream
robots, models, methods and benchmarks of its field behind one unified interface.

<p align="center">
  <img width="70%" alt="hiAgent overview. hiUI on top (44 robot configs, 9 pages, HTTP and MCP API) drives a robot through hiRobot, runs, watches and drives hiBench episodes, and hosts MCP tools that hiAgent acts through under a person's supervision. The hiAgent framework, the core (14 agents, any model backend), calls hiLLM (8 model families) for the model and reaches hiTool (12 perception and planning tools), hiVLA (10 VLA model types) and hiRobot over MCP; hiVLA's action chunks go to hiRobot. hiRobot (20+ robot bodies, hands, grippers and cameras, 15 MuJoCo sim robots) drives real robots and simulators, with hiWBC (16 whole-body controllers) as its whole-body-control layer. hiBench (20+ benchmark suites) scores agents and VLAs through a hiRobot Robot. A footer has the hi logo, the hiAgent title, github.com/humanoidintelligence, a QR code for the Feishu group and the OpenMOSS logo." src="assets/overview-light.png">
</p>

- **[hiUI](https://github.com/humanoidintelligence/hiUI)** — Interface for hi-Series Agentic Robot Software Stacks.
- **[hiAgent](https://github.com/humanoidintelligence/hiAgent)** — A Unified Modular Framework for Robot Agents.
- **[hiLLM](https://github.com/humanoidintelligence/hiLLM)** — A Unified LLM Serving Layer for Robot Agents.
- **[hiTool](https://github.com/humanoidintelligence/hiTool)** — A Unified MCP Tool Layer for Robot Agents.
- **[hiVLA](https://github.com/humanoidintelligence/hiVLA)** — A Unified Serving Layer For Deploying Diverse VLA Models.
- **[hiWBC](https://github.com/humanoidintelligence/hiWBC)** — A Unified Whole-Body Control Layer For Humanoid Robots.
- **[hiRobot](https://github.com/humanoidintelligence/hiRobot)** — A Unified Interface Layer For Controlling Diverse Robots.
- **[hiBench](https://github.com/humanoidintelligence/hiBench)** — A Unified Benchmark Layer For Evaluating Robot Policies.

## Contact

- GitHub: [@humanoidintelligence](https://github.com/humanoidintelligence)
- Hugging Face: [@humanoidintelligence](https://huggingface.co/humanoidintelligence)
- Email: pengli.ds [at] gmail.com, xpqiu [at] fudan.edu.cn
