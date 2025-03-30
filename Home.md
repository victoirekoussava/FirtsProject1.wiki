import 'package:flutter/material.dart';

class StockScreen extends StatefulWidget {
  const StockScreen({Key? key}) : super(key: key);

  @override
  State<StockScreen> createState() => _StockScreenState();
}

class _StockScreenState extends State<StockScreen> {
  String searchQuery = "";
  String selectedCategory = "Toutes";
  DateTime? selectedDateTime;
  String selectedStockLevel = "Tous";

  final List<Map<String, dynamic>> stockList = [
    {"name": "Produit A", "category": "Cat1", "date": DateTime(2025, 3, 20, 10, 30), "stock": 10, "supplier": "Fournisseur A"},
    {"name": "Produit B", "category": "Cat2", "date": DateTime(2025, 3, 21, 14, 15), "stock": 5, "supplier": "Fournisseur B"},
    {"name": "Produit C", "category": "Cat1", "date": DateTime(2025, 3, 22, 9, 0), "stock": 2, "supplier": "Fournisseur C"},
  ];

  List<Map<String, dynamic>> get filteredStock {
    return stockList.where((stock) {
      final matchesSearch = stock['name'].toLowerCase().contains(searchQuery.toLowerCase());
      final matchesCategory = selectedCategory == "Toutes" || stock['category'] == selectedCategory;
      final matchesDate = selectedDateTime == null || stock['date'].isAtSameMomentAs(selectedDateTime!);
      final matchesStockLevel = selectedStockLevel == "Tous" ||
          (selectedStockLevel == "Faible" && stock['stock'] < 5) ||
          (selectedStockLevel == "Moyen" && stock['stock'] >= 5 && stock['stock'] < 10) ||
          (selectedStockLevel == "Élevé" && stock['stock'] >= 10);
      return matchesSearch && matchesCategory && matchesDate && matchesStockLevel;
    }).toList();
  }

  // Fonction pour générer un rapport simple à afficher sur la vue
  void navigateToReportPage(BuildContext context) {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => ReportPage(stockList: filteredStock),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Gestion du Stock")),
      body: SingleChildScrollView(
        child: Column(
          children: [
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: TextField(
                decoration: const InputDecoration(
                  labelText: "Rechercher",
                  border: OutlineInputBorder(),
                  prefixIcon: Icon(Icons.search),
                ),
                onChanged: (value) => setState(() => searchQuery = value),
              ),
            ),
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: DropdownButtonFormField<String>(
                value: selectedCategory,
                items: ["Toutes", "Cat1", "Cat2"]
                    .map((e) => DropdownMenuItem(value: e, child: Text(e)))
                    .toList(),
                onChanged: (value) => setState(() => selectedCategory = value!),
                decoration: const InputDecoration(labelText: "Catégorie", border: OutlineInputBorder()),
              ),
            ),
            Padding(
              padding: const EdgeInsets.all(8.0),
              child: DropdownButtonFormField<String>(
                value: selectedStockLevel,
                items: ["Tous", "Faible", "Moyen", "Élevé"]
                    .map((e) => DropdownMenuItem(value: e, child: Text(e)))
                    .toList(),
                onChanged: (value) => setState(() => selectedStockLevel = value!),
                decoration: const InputDecoration(labelText: "Niveau de stock", border: OutlineInputBorder()),
              ),
            ),
            SizedBox(
              height: 400,
              child: ListView.builder(
                itemCount: filteredStock.length,
                itemBuilder: (context, index) {
                  final stock = filteredStock[index];
                  return Card(
                    child: ListTile(
                      title: Text(stock['name']),
                      subtitle: Text("Catégorie: ${stock['category']} - Stock: ${stock['stock']}"),
                      trailing: Text("${stock['date'].toLocal()}"),
                    ),
                  );
                },
              ),
            ),
            ElevatedButton(
              onPressed: () => navigateToReportPage(context),
              child: const Text("Voir le Rapport"),
            ),
          ],
        ),
      ),
    );
  }
}

class ReportPage extends StatelessWidget {
  final List<Map<String, dynamic>> stockList;

  const ReportPage({Key? key, required this.stockList}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Rapport d'Inventaire")),
      body: Padding(
        padding: const EdgeInsets.all(8.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'Rapport d\'Inventaire:',
              style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 16),
            DataTable(
              columns: const [
                DataColumn(label: Text('Nom')),
                DataColumn(label: Text('Quantité')),
                DataColumn(label: Text('Fournisseur')),
                DataColumn(label: Text('Date d\'entrée')),
              ],
              rows: stockList.map((stock) {
                return DataRow(
                  cells: [
                    DataCell(Text(stock['name'])),
                    DataCell(Text(stock['stock'].toString())),
                    DataCell(Text(stock['supplier'])),
                    DataCell(Text(stock['date'].toLocal().toString())),
                  ],
                );
              }).toList(),
            ),
          ],
        ),
      ),
    );
  }
}
