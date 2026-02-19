# Analyse-Funktion-
 def analyse_daten(daten):     """     Analysiert eine Liste von Zahlen und gibt einfache Statistiken zurück.     """  if not daten:         return "Die Datenliste ist leer."      ergebnis = {         "Anzahl": len(daten),         "Minimum": min(daten),         "Maximum": max(daten),         "Mittelwert": sum(daten) / len(daten),  
