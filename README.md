import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() {
  runApp(const CuacaApp());
}

class CuacaApp extends StatelessWidget {
  const CuacaApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Cuaca Jakarta',
      theme: ThemeData(
        primarySwatch: Colors.blue,
        useMaterial3: true,
      ),
      home: const CuacaHomePage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class CuacaHomePage extends StatefulWidget {
  const CuacaHomePage({super.key});

  @override
  State<CuacaHomePage> createState() => _CuacaHomePageState();
}

class _CuacaHomePageState extends State<CuacaHomePage> {
  List<Map<String, dynamic>> weatherData = [];
  bool isLoading = true;
  String errorMessage = '';

  @override
  void initState() {
    super.initState();
    fetchWeatherData();
  }

  Future<void> fetchWeatherData() async {
    setState(() {
      isLoading = true;
      errorMessage = '';
    });

    try {
      final response = await http.get(
        Uri.parse(
            'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'),
      );

      if (response.statusCode == 200) {
        final data = json.decode(response.body);
        final List<String> times = List<String>.from(data['hourly']['time']);
        final List<double> temps =
            List<double>.from(data['hourly']['temperature_2m']);

        setState(() {
          weatherData = List.generate(
            times.length,
            (index) => {
              'time': times[index],
              'temperature_2m': temps[index],
            },
          );
          isLoading = false;
        });
      } else {
        throw Exception('Gagal memuat data');
      }
    } catch (e) {
      setState(() {
        errorMessage = 'Error: $e';
        isLoading = false;
      });
    }
  }

  String formatTime(String isoTime) {
    final dateTime = DateTime.parse(isoTime);
    return '${dateTime.day}/${dateTime.month} ${dateTime.hour}:00';
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Cuaca Jakarta - Prakiraan Per Jam'),
        centerTitle: true,
        backgroundColor: Colors.blue[700],
        foregroundColor: Colors.white,
      ),
      body: isLoading
          ? const Center(child: CircularProgressIndicator())
          : errorMessage.isNotEmpty
              ? Center(
                  child: Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      const Icon(Icons.error, color: Colors.red, size: 64),
                      const SizedBox(height: 16),
                      Text(errorMessage),
                      const SizedBox(height: 16),
                      ElevatedButton(
                        onPressed: fetchWeatherData,
                        child: const Text('Coba Lagi'),
                      ),
                    ],
                  ),
                )
              : Column(
                  children: [
                    const Padding(
                      padding: EdgeInsets.all(12.0),
                      child: Card(
                        child: Padding(
                          padding: EdgeInsets.all(12.0),
                          child: Row(
                            mainAxisAlignment: MainAxisAlignment.center,
                            children: [
                              Icon(Icons.location_on, color: Colors.red),
                              SizedBox(width: 8),
                              Text(
                                'Jakarta (Lat: -6.2, Long: 106.8)',
                                style: TextStyle(fontSize: 16),
                              ),
                            ],
                          ),
                        ),
                      ),
                    ),
                    Expanded(
                      child: ListView.builder(
                        itemCount: weatherData.length,
                        itemBuilder: (context, index) {
                          final item = weatherData[index];
                          final time = formatTime(item['time']);
                          final temp = item['temperature_2m'];

                          return Card(
                            margin: const EdgeInsets.symmetric(
                                vertical: 4, horizontal: 8),
                            child: ListTile(
                              leading: CircleAvatar(
                                backgroundColor: temp >= 30
                                    ? Colors.red[100]
                                    : temp >= 25
                                        ? Colors.orange[100]
                                        : Colors.blue[100],
                                child: Text(
                                  '${temp.toStringAsFixed(1)}°',
                                  style: const TextStyle(
                                    fontWeight: FontWeight.bold,
                                    color: Colors.black87,
                                  ),
                                ),
                              ),
                              title: Text(time),
                              trailing: Text(
                                '${temp.toStringAsFixed(1)} °C',
                                style: TextStyle(
                                  fontWeight: FontWeight.bold,
                                  color: temp >= 30
                                      ? Colors.red[700]
                                      : temp >= 25
                                          ? Colors.orange[700]
                                          : Colors.blue[700],
                                ),
                              ),
                            ),
                          );
                        },
                      ),
                    ),
                  ],
                ),
      floatingActionButton: FloatingActionButton(
        onPressed: fetchWeatherData,
        child: const Icon(Icons.refresh),
      ),
    );
  }
}
