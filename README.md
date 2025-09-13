<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calcul de l'équilibrage d'un ascenseur</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            background-color: #f4f4f4;
            line-height: 1.6;
        }
        .container {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        h1, h2 {
            color: #333;
            text-align: center;
        }
        .explanation {
            margin-bottom: 30px;
            padding: 15px;
            background-color: #f9f9f9;
            border-left: 5px solid #007BFF;
        }
        .input-group {
            margin: 15px 0;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        label {
            width: 300px;
            text-align: left;
            font-size: 16px;
        }
        input, select {
            padding: 8px;
            width: 150px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 16px;
        }
        button {
            padding: 10px 20px;
            background-color: #007BFF;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        button:hover {
            background-color: #0056b3;
        }
        #result {
            margin-top: 20px;
            font-size: 18px;
            font-weight: bold;
            color: #333;
            text-align: center;
        }
        .error {
            color: red;
            font-size: 14px;
        }
        .note {
            font-style: italic;
            color: #555;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Calcul de l'équilibrage d'un ascenseur</h1>

        <!-- Section explicative -->
        <div class="explanation">
            <h2>Comment fonctionne l'équilibrage ?</h2>
            <p>L'équilibrage standard d'un ascenseur est à <strong>50 %</strong>, où le poids du contrepoids équivaut au poids de la cabine plus la moitié de la charge utile. Cela minimise l'effort du moteur.</p>
            <p><strong>Comportement :</strong></p>
            <ul>
                <li>Si la charge est <strong>inférieure à 50 %</strong> (ex. : -40 % de la charge utile), l'ascenseur dérive vers le <strong>haut</strong> (contrepoids plus lourd).</li>
                <li>Si la charge est <strong>supérieure à 50 %</strong> (ex. : +40 % de la charge utile), l'ascenseur dérive vers le <strong>bas</strong> (cabine plus lourde).</li>
            </ul>
            <p>Entrez les poids en kilogrammes (kg) pour calculer l'équilibrage et tester les scénarios.</p>
        </div>

        <!-- Calculatrice -->
        <h2>Calculer l'équilibrage</h2>
        <div class="input-group">
            <label for="cabinWeight">Poids de la cabine (kg) :</label>
            <input type="number" id="cabinWeight" step="0.1" min="0" required>
        </div>
        <div class="input-group">
            <label for="payload">Charge utile totale (kg) :</label>
            <input type="number" id="payload" step="0.1" min="0" required>
        </div>
        <div class="input-group">
            <label for="counterweight">Poids du contrepoids (kg) :</label>
            <input type="number" id="counterweight" step="0.1" min="0" required>
        </div>
        <div class="input-group">
            <label for="testLoad">Charge ajoutée/retirée (kg, négatif pour retirer) :</label>
            <input type="number" id="testLoad" step="0.1" required>
        </div>
        <button onclick="calculateBalance()">Calculer</button>

        <div id="result"></div>
    </div>

    <script>
        function calculateBalance() {
            // Récupérer les valeurs des champs
            const cabinWeight = parseFloat(document.getElementById('cabinWeight').value);
            const payload = parseFloat(document.getElementById('payload').value);
            const counterweight = parseFloat(document.getElementById('counterweight').value);
            const testLoad = parseFloat(document.getElementById('testLoad').value);
            const resultDiv = document.getElementById('result');

            // Vérifier que les valeurs sont valides
            if (isNaN(cabinWeight) || isNaN(payload) || isNaN(counterweight) || isNaN(testLoad) || 
                cabinWeight < 0 || payload < 0 || counterweight < 0) {
                resultDiv.innerHTML = '<span class="error">Veuillez entrer des valeurs valides (poids ≥ 0).</span>';
                return;
            }

            // Calculer l'équilibrage standard (50 %)
            const standardBalanceWeight = cabinWeight + (payload * 0.5);
            const standardBalancePercent = 50;

            // Calculer l'équilibrage actuel
            const currentLoad = cabinWeight + (payload * 0.5) + testLoad;
            const currentBalancePercent = (counterweight / (cabinWeight + payload)) * 100;

            // Déterminer la direction de dérive
            let direction;
            if (currentLoad < counterweight) {
                direction = "L'ascenseur dérive vers le <strong>haut</strong> (contrepoids plus lourd).";
            } else if (currentLoad > counterweight) {
                direction = "L'ascenseur dérive vers le <strong>bas</strong> (cabine plus lourde).";
            } else {
                direction = "L'ascenseur est <strong>équilibré</strong> (pas de dérive).";
            }

            // Afficher les résultats
            let result = `
                <p>Poids pour un équilibrage à 50 % : <strong>${standardBalanceWeight.toFixed(2)} kg</strong></p>
                <p>Équilibrage actuel : <strong>${currentBalancePercent.toFixed(2)} %</strong></p>
                <p>Charge totale dans la cabine (avec test) : <strong>${currentLoad.toFixed(2)} kg</strong></p>
                <p>Poids du contrepoids : <strong>${counterweight.toFixed(2)} kg</strong></p>
                <p>${direction}</p>
            `;

            // Ajouter des remarques pour les tests spécifiques (±40 %)
            const testLoadMinus40 = -0.4 * payload;
            const testLoadPlus40 = 0.4 * payload;
            result += `
                <p class="note">Test avec -40 % de la charge utile (${testLoadMinus40.toFixed(2)} kg) : 
                    ${cabinWeight + (payload * 0.5) + testLoadMinus40 < counterweight ? "Dérive vers le haut" : "Équilibré ou dérive vers le bas"}.</p>
                <p class="note">Test avec +40 % de la charge utile (${testLoadPlus40.toFixed(2)} kg) : 
                    ${cabinWeight + (payload * 0.5) + testLoadPlus40 > counterweight ? "Dérive vers le bas" : "Équilibré ou dérive vers le haut"}.</p>
            `;

            resultDiv.innerHTML = result;
        }
    </script>
</body>
</html># agenda
programme html
