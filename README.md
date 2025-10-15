from langchain\_community.utilities import SQLDatabase

from langchain.chains import create\_sql\_query\_chain

from langchain\_openai import ChatOpenAI

from dotenv import load\_dotenv

import os



\# Carrega variáveis do .env

load\_dotenv()



\# Conecta ao banco loja\_grande.db

db\_uri = os.getenv("SQL\_CONNECTIONSTRING")

if not db\_uri:

&nbsp;   raise ValueError(" SQL\_CONNECTIONSTRING não encontrado no .env")

db = SQLDatabase.from\_uri(db\_uri)



\# Cria o modelo GPT

api\_key = os.getenv("API\_KEY")

if not api\_key:

&nbsp;   raise ValueError(" API\_KEY não encontrado no .env")

llm = ChatOpenAI(model="gpt-3.5-turbo", api\_key=api\_key)





\# Cria a chain SQL + GPT

chain = create\_sql\_query\_chain(llm, db)



\# Lista de perguntas de teste

perguntas = \[

&nbsp;   "Quais são os nomes dos clientes cadastrados?",

&nbsp;   "Quais clientes compraram produtos da categoria 'Informática'?",

&nbsp;   "Qual é o total gasto por cada cliente?",

&nbsp;   "Liste todos os produtos da categoria 'Vestuario'.",

&nbsp;   "Quem comprou mais produtos?"

]



\# Executa as perguntas

for pergunta in perguntas:

&nbsp;   print(f"\\n Pergunta: {pergunta}")

&nbsp;   try:

&nbsp;       resposta = chain.invoke({"question": pergunta})

&nbsp;       # Exibe de forma legível

&nbsp;       if isinstance(resposta, dict) and "result" in resposta:

&nbsp;           print(f" Resposta: {resposta\['result']}")

&nbsp;       else:

&nbsp;           print(f" Resposta: {resposta}")

&nbsp;   except Exception as e:

&nbsp;       print(" Ocorreu um erro:")

&nbsp;       print(e)



