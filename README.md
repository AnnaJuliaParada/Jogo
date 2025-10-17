import React from "react";
import Game from "./components/Game";

export default function App() {
  return <Game />;
}
import React, { useState } from "react";
import CategorySelector from "./CategorySelector";
import ChallengeCard from "./ChallengeCard";
import ScoreBoard from "./ScoreBoard";
import actions from "../data/actions.json";
import questions from "../data/questions.json";
import music from "../data/music.json";

const categories = [
  { key: "Ação", label: "Imagem & Ação" },
  { key: "Quiz", label: "Perguntas & Respostas" },
  { key: "Cantarolar", label: "Cantarolando com Uma Palavra" },
  { key: "Aleatório", label: "Aleatório" }
];

export default function Game() {
  const [categoria, setCategoria] = useState(null);
  const [pontuacao, setPontuacao] = useState(0);
  const [rodada, setRodada] = useState(0);

  function sortearDesafio() {
    if (categoria === "Ação") return { tipo: "Ação", ...actions[rodada % actions.length] };
    if (categoria === "Quiz") return { tipo: "Quiz", ...questions[rodada % questions.length] };
    if (categoria === "Cantarolar") return { tipo: "Cantarolar", ...music[rodada % music.length] };
    // Aleatório
    const todas = [
      { tipo: "Ação", ...actions[rodada % actions.length] },
      { tipo: "Quiz", ...questions[rodada % questions.length] },
      { tipo: "Cantarolar", ...music[rodada % music.length] }
    ];
    return todas[Math.floor(Math.random() * todas.length)];
  }

  function proximaRodada() {
    setRodada(rodada + 1);
  }

  return (
    <div style={{
      background: "#2d0036",
      color: "#fff",
      minHeight: "100vh",
      padding: "1rem"
    }}>
      <h1 style={{ color: "#ff6f00", textAlign: "center" }}>Desafio Halloween 🎃</h1>
      <ScoreBoard pontos={pontuacao} />
      {!categoria && (
        <CategorySelector categorias={categories} setCategoria={setCategoria} />
      )}
      {categoria && (
        <ChallengeCard
          categoria={categoria}
          desafio={sortearDesafio()}
          proximaRodada={proximaRodada}
          setPontuacao={setPontuacao}
          pontuacao={pontuacao}
        />
      )} 
      import React from "react";

export default function CategorySelector({ categorias, setCategoria }) {
  return (
    <div style={{
      display: "flex",
      flexDirection: "column",
      gap: "1rem",
      alignItems: "center",
      margin: "2rem 0"
    }}>
      <h2>Escolha uma categoria:</h2>
      {categorias.map(cat => (
        <button
          key={cat.key}
          onClick={() => setCategoria(cat.key)}
          style={{
            background: "#ff6f00",
            color: "#000",
            fontWeight: "bold",
            padding: "1rem 2rem",
            borderRadius: "8px",
            fontSize: "1.2rem",
            border: "none",
            boxShadow: "0 0 5px #0004"
          }}
        >
          {cat.label}
        </button>
      ))}
    </div>
  );
}import React, { useState } from "react";

export default function ChallengeCard({
  categoria,
  desafio,
  proximaRodada,
  setPontuacao,
  pontuacao
}) {
  const [resposta, setResposta] = useState("");
  const [acertou, setAcertou] = useState(null);

  function conferirResposta() {
    if (desafio.tipo === "Quiz") {
      setAcertou(resposta === desafio.resposta);
      if (resposta === desafio.resposta) setPontuacao(pontuacao + 10);
    } else if (desafio.tipo === "Ação") {
      // Pontuação manual
      setAcertou(true);
      setPontuacao(pontuacao + 10);
    } else if (desafio.tipo === "Cantarolar") {
      // Pontuação manual
      setAcertou(true);
      setPontuacao(pontuacao + 10);
    }
  }

  return (
    <div style={{
      margin: "2rem auto",
      maxWidth: "400px",
      background: "#32003a",
      borderRadius: "12px",
      padding: "2rem",
      boxShadow: "0 0 24px #0006"
    }}>
      {desafio.tipo === "Quiz" && (
        <>
          <h2>Pergunta:</h2>
          <p>{desafio.pergunta}</p>
          <div style={{ display: "flex", flexDirection: "column", gap: "0.7rem" }}>
            {desafio.alternativas.map(a => (
              <button
                key={a}
                onClick={() => setResposta(a)}
                style={{
                  background: resposta === a ? "#ff6f00" : "#fff",
                  color: resposta === a ? "#fff" : "#000",
                  border: "none",
                  borderRadius: "6px",
                  padding: "0.7rem"
                }}
              >
                {a}
              </button>
            ))}
          </div>
          <button
            onClick={conferirResposta}
            style={{
              marginTop: "1rem",
              background: "#ff6f00",
              color: "#000",
              fontWeight: "bold",
              borderRadius: "6px",
              border: "none",
              padding: "0.7rem 1.5rem"
            }}
          >
            Conferir
          </button>
          {acertou !== null && (
            <div style={{ marginTop: "1rem", fontWeight: "bold" }}>
              {acertou ? "Acertou! 🎉 +10 pontos" : "Errou! 😢"}
              <button
                onClick={proximaRodada}
                style={{
                  marginTop: "1rem",
                  background: "#ff6f00",
                  color: "#000",
                  fontWeight: "bold",
                  borderRadius: "6px",
                  border: "none",
                  padding: "0.7rem 1.5rem"
                }}
              >
              [
  { "palavra": "Gato", "dica": "Animal doméstico" },
  { "palavra": "Pizza", "dica": "Comida italiana" },
  { "palavra": "Girafa", "dica": "Animal com pescoço longo" }
  // ... continue com seus desafios!
]
                Próxima rodada
              </button>
            </div>
          )}
        </>
      )}

 {desafio.tipo === "Ação" && (
        <>
          <h2>Imagem & Ação:</h2>
          <p><b>{desafio.palavra}</b></p>
          <p>{desafio.dica}</p>
          <button
            onClick={conferirResposta}
            style={{
              marginTop: "1rem",
              background: "#ff6f00",
              color: "#000",
              fontWeight: "bold",
              borderRadius: "6px",
              border: "none",
              padding: "0.7rem 1.5rem"
            }}
          >
            Ganhei pontos!
          </button>
          {acertou && (
            <div style={{ marginTop: "1rem", fontWeight: "bold" }}>
              +10 pontos!
              <button
                onClick={proximaRodada}
                style={{
                  marginTop: "1rem",
                  background: "#ff6f00",
                  color: "#000",
                  fontWeight: "bold",
                  borderRadius: "6px",
                  border: "none",
                  padding: "0.7rem 1.5rem"
                }}
              >[
  { "palavra": "Gato", "dica": "Animal doméstico" },
  { "palavra": "Pizza", "dica": "Comida italiana" },
  { "palavra": "Girafa", "dica": "Animal com pescoço longo" }
  // ... continue com seus desafios!
]
                Próxima rodada
              </button>
            </div>
          )}
        </>
      )}

  {desafio.tipo === "Cantarolar" && (
        <>
          <h2>Cantarolando com uma palavra:</h2>
          <p>Palavra: <b>{desafio.palavra}</b></p>
          <p>Música: <i>{desafio.musica}</i></p>
          <p>Cantor(a): <i>{desafio.cantor}</i></p>
          <button
            onClick={conferirResposta}
            style={{
              marginTop: "1rem",
              background: "#ff6f00",
              color: "#000",
              fontWeight: "bold",
              borderRadius: "6px",
              border: "none",
              padding: "0.7rem 1.5rem"
            }}
          >
            Ganhei pontos!
          </button>
          {acertou && (
            <div style={{ marginTop: "1rem", fontWeight: "bold" }}>
              +10 pontos!
              <button
                onClick={proximaRodada}
                style={{
                  marginTop: "1rem",
                  background: "#ff6f00",
                  color: "#000",
                  fontWeight: "bold",
                  borderRadius: "6px",
                  border: "none",
                  padding: "0.7rem 1.5rem"
                }}
              >
                Próxima rodada
              </button>
            </div>
          )}
        </>
      )}
    </div>
  );
} [
  {
    "palavra": "VAMPIRO",
    "musica": "Garota de Ipanema",
    "cantor": "Tom Jobim & Vinicius de Moraes"
  },
  {
    "palavra": "ABÓBORA",
    "musica": "Exagerado",
    "cantor": "Cazuza"
  }
  // ... continue com suas músicas!
]
import React from "react";

export default function ScoreBoard({ pontos }) {
  return (
    <div style={{
      background: "#1a0020",
      color: "#ff6f00",
      padding: "0.7rem 1.5rem",
      borderRadius: "8px",
      fontWeight: "bold",
      fontSize: "1.2rem",
      textAlign: "center",
      marginBottom: "1rem"
    }}>
      Pontuação Geral: {pontos}
    </div>
  );
} 
    </div>
  );
}
