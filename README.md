<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Agendamento de Estúdio de Unhas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #fff0f5;
      margin: 0;
      padding: 0;
    }

    header {
      background: #d81b60;
      color: white;
      padding: 1rem;
      text-align: center;
    }

    main {
      max-width: 600px;
      margin: 2rem auto;
      background: white;
      padding: 2rem;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    h2 {
      color: #d81b60;
    }

    label {
      display: block;
      margin-top: 1rem;
    }

    input, select {
      width: 100%;
      padding: 0.5rem;
      margin-top: 0.3rem;
      border: 1px solid #ccc;
      border-radius: 4px;
    }

    button {
      background: #d81b60;
      color: white;
      border: none;
      padding: 0.7rem 1.2rem;
      margin-top: 1rem;
      cursor: pointer;
      border-radius: 4px;
    }

    button:hover {
      background: #ad1457;
    }

    .agendamentos {
      margin-top: 2rem;
    }

    .agendamento {
      background: #fce4ec;
      padding: 1rem;
      margin-bottom: 1rem;
      border-left: 4px solid #d81b60;
    }
  </style>
</head>
<body>

  <header>
    <h1>Studio Glam - Agendamento</h1>
  </header>

  <main>
    <h2>Agende seu horário</h2>
    <form id="formAgendamento">
      <label for="nome">Nome completo:</label>
      <input type="text" id="nome" name="nome" required />

      <label for="data">Data:</label>
      <input type="date" id="data" name="data" required />

      <label for="hora">Hora:</label>
      <input type="time" id="hora" name="hora" required />

      <label for="servico">Serviço:</label>
      <select id="servico" name="servico" required>
        <option value="">Selecione</option>
        <option value="Manicure">Manicure</option>
        <option value="Pedicure">Pedicure</option>
        <option value="Alongamento de Unha">Alongamento de Unha</option>
        <option value="Esmaltação em Gel">Esmaltação em Gel</option>
      </select>

      <button type="submit">Agendar</button>
    </form>

    <div class="agendamentos">
      <h2>Agendamentos</h2>
      <div id="listaAgendamentos"></div>
    </div>
  </main>

  <script>
    const form = document.getElementById('formAgendamento');
    const listaAgendamentos = document.getElementById('listaAgendamentos');

    form.addEventListener('submit', function(event) {
      event.preventDefault();

      const nome = form.nome.value;
      const data = form.data.value;
      const hora = form.hora.value;
      const servico = form.servico.value;

      if (!nome || !data || !hora || !servico) {
        alert("Por favor, preencha todos os campos.");
        return;
      }

      const agendamento = document.createElement('div');
      agendamento.className = 'agendamento';
      agendamento.innerHTML = `
        <strong>${nome}</strong><br/>
        Serviço: ${servico}<br/>
        Data: ${data}<br/>
        Hora: ${hora}
      `;

      listaAgendamentos.appendChild(agendamento);

      form.reset();
    });
  </script>

</body>
</html>
