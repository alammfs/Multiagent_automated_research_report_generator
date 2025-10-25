google docs- https://docs.google.com/document/d/1VlHirN62sWE1CwXr4v2YM40sg8luskD6VY4A2gKOHK4/edit?tab=t.0
Project Github: https://github.com/sunnysavita10/automated-research-report-generation
Agentic AI with Langgrapg- https://www.youtube.com/playlist?list=PLQxDHpeGU14AJ4sBRWLBqjMthxrLXJmgF
Also went through -basics of langchain and langgraph

[build-system]
requires = ["setuptools>=68"]         # PEP 660 editable support ke liye naya setuptools
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
include = ["research_and_analyst"]

>uv add -r requirements.txt
Using CPython 3.11.13
Creating virtual environment at: .venv
error: Requirement name `multiagent-automated-research-report-generator` matches project name `multiagent-automated-research-report-generator`, but self-dependencies are not permitted 
without the `--dev` or `--optional` flags. If your project name (`multiagent-automated-research-report-generator`) is shadowing that of a third-party dependency, consider renaming the 
project.

uv pip uninstall <package name> to uninstall a package
Langsmith - need to check in chatgpt
after defining the graph, you can convert it to graph app by calling
graph = builder.compile(xx,xx)
and can see how the flow will look like using image
from IPython.display import Image, display
display(Image(graph.get_graph(xray=1).draw_mermaid_png()))
pydantic model
Pydantic is a Python library for defining data models with validation and type safety
from pydantic import BaseModel
class Person(BaseModel):
    name: str
    age: int
If you create an instance:
p = Person(name="Alice", age="25")
p.age will automatically converted to integer.
LangChain and LangGraph both need a consistent way to:
Define inputs and outputs of tools, nodes, and agents.
Serialize / deserialize messages to and from the LLM.
Validate data moving through the graph or between components.
in short they describe the schema for structured communication.
in case of LangGraph we used pydantic model for passing data between graph nodes/state

for gen AI jobs gen AI/ML concept, agents RAG, langchain and langraph are very important so deep dive into these.
gen ai engineer langraph plays an important role
parallelization in langgraph
topic - how generative AI help in drug discovery
human feedback - how generative AI help in clinical trials along with drug discovery
guardrails a framework
savita sir ipynb - https://colab.research.google.com/drive/19u8mcmEqvS86ORQsmE5GzS_SMgGxjyBd?usp=sharing4
wipe coding - github copilot, cloude, chatgpt
learn ai
do development in ai, RAG Agents
Take architectural knowledge.
cloud, how to sclae app
LLD design, complete LLD design pattern


