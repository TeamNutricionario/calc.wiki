<!-- Campos de entrada -->
<div class="form-container">
    <label for="peso">Peso atual:</label>
    <input type="number" id="peso" />
    <br />
    <label for="quantidadeSuplemento">Quantidade diária atual de suplemento:</label>
    <input type="number" id="quantidadeSuplemento" />
    <br />
    <label for="nivelSéricoAtual">Nível sérico atual:</label>
    <input type="number" id="nivelSéricoAtual" />
    <br />
    <label for="nivelSéricoDesejado">Nível sérico desejado:</label>
    <input type="number" id="nivelSéricoDesejado" />
    <br />
</div>

<!-- Botão para calcular a ingestão estimada de vitamina D -->
<button type="button" onclick="calcularIngestaoVitaminaD()">Calcular</button>

<!-- Elemento HTML para exibir o resultado da dose de manutenção -->
<p id="resultadoDoseManutencao"></p>

<script>
    function calcularIngestaoVitaminaD() {
        // Obter os valores dos campos de entrada
        var peso = document.getElementById("peso").value;
        var quantidadeSuplemento = document.getElementById("quantidadeSuplemento").value;
        var nivelSéricoAtual = document.getElementById("nivelSéricoAtual").value;
        var nivelSéricoDesejado = document.getElementById("nivelSéricoDesejado").value;

        // Realizar o cálculo da dose de manutenção
        var doseManutencao = (nivelSéricoDesejado - nivelSéricoAtual) * 40 * peso / 1000;
        
        // Limitar a dose de manutenção a um máximo de 10.000 UI/dia
        doseManutencao = Math.min(doseManutencao, 10000);

        // Exibir o resultado no elemento HTML
        document.getElementById("resultadoDoseManutencao").textContent = "Dose de manutenção: " + doseManutencao.toFixed(0) + " IU (25 mcg) por dia";
    }
</script>
