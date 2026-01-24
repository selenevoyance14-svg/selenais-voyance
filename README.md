import React, { useState } from 'react';
import { FileText, Download, Sparkles, Check, Zap } from 'lucide-react';

export default function CVGeneratorSaaS() {
  const [formData, setFormData] = useState({
    fullName: '',
    email: '',
    phone: '',
    location: '',
    title: '',
    summary: '',
    experience: [{ company: '', position: '', period: '', description: '' }],
    education: [{ school: '', degree: '', year: '' }],
    skills: ''
  });
  
  const [template, setTemplate] = useState('modern');
  const [showPaywall, setShowPaywall] = useState(false);
  const [isPremium, setIsPremium] = useState(false);

  const handleInputChange = (e, section, index, field) => {
    if (section) {
      const newData = { ...formData };
      newData[section][index][field] = e.target.value;
      setFormData(newData);
    } else {
      setFormData({ ...formData, [e.target.name]: e.target.value });
    }
  };

  const addExperience = () => {
    setFormData({
      ...formData,
      experience: [...formData.experience, { company: '', position: '', period: '', description: '' }]
    });
  };

  const addEducation = () => {
    setFormData({
      ...formData,
      education: [...formData.education, { school: '', degree: '', year: '' }]
    });
  };

  const handleDownload = () => {
    if (!isPremium) {
      setShowPaywall(true);
      return;
    }
    
    // Simulation du téléchargement
    alert('Votre CV est en cours de génération ! (Intégration Stripe + génération PDF à ajouter)');
  };

  const handleUpgrade = () => {
    // Simulation paiement Stripe
    setIsPremium(true);
    setShowPaywall(false);
    alert('Paiement simulé ! Intégrez Stripe avec : npm install @stripe/stripe-js');
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 via-white to-purple-50">
      {/* Header */}
      <header className="bg-white shadow-sm border-b">
        <div className="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
          <div className="flex items-center gap-2">
            <FileText className="w-8 h-8 text-blue-600" />
            <h1 className="text-2xl font-bold text-gray-900">CV<span className="text-blue-600">Pro</span></h1>
          </div>
          {!isPremium && (
            <button 
              onClick={() => setShowPaywall(true)}
              className="bg-gradient-to-r from-blue-600 to-purple-600 text-white px-6 py-2 rounded-lg font-semibold hover:shadow-lg transition flex items-center gap-2"
            >
              <Sparkles className="w-4 h-4" />
              Passer Premium - 15€
            </button>
          )}
          {isPremium && (
            <div className="flex items-center gap-2 bg-gradient-to-r from-blue-600 to-purple-600 text-white px-4 py-2 rounded-lg">
              <Check className="w-5 h-5" />
              <span className="font-semibold">Compte Premium</span>
            </div>
          )}
        </div>
      </header>

      <div className="max-w-7xl mx-auto px-4 py-8">
        <div className="grid lg:grid-cols-2 gap-8">
          {/* Formulaire */}
          <div className="bg-white rounded-xl shadow-lg p-6 space-y-6">
            <div>
              <h2 className="text-2xl font-bold text-gray-900 mb-2">Créez votre CV professionnel</h2>
              <p className="text-gray-600">Optimisé pour passer les systèmes ATS</p>
            </div>

            {/* Informations personnelles */}
            <div className="space-y-4">
              <h3 className="font-semibold text-lg text-gray-900">Informations personnelles</h3>
              <input
                type="text"
                name="fullName"
                placeholder="Nom complet"
                value={formData.fullName}
                onChange={handleInputChange}
                className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
              <div className="grid grid-cols-2 gap-4">
                <input
                  type="email"
                  name="email"
                  placeholder="Email"
                  value={formData.email}
                  onChange={handleInputChange}
                  className="px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
                <input
                  type="tel"
                  name="phone"
                  placeholder="Téléphone"
                  value={formData.phone}
                  onChange={handleInputChange}
                  className="px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                />
              </div>
              <input
                type="text"
                name="location"
                placeholder="Ville, Pays"
                value={formData.location}
                onChange={handleInputChange}
                className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
              <input
                type="text"
                name="title"
                placeholder="Titre professionnel"
                value={formData.title}
                onChange={handleInputChange}
                className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
              <textarea
                name="summary"
                placeholder="Résumé professionnel (2-3 phrases)"
                value={formData.summary}
                onChange={handleInputChange}
                rows="3"
                className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
            </div>

            {/* Expérience */}
            <div className="space-y-4">
              <div className="flex justify-between items-center">
                <h3 className="font-semibold text-lg text-gray-900">Expérience professionnelle</h3>
                <button onClick={addExperience} className="text-blue-600 text-sm font-semibold hover:text-blue-700">
                  + Ajouter
                </button>
              </div>
              {formData.experience.map((exp, idx) => (
                <div key={idx} className="p-4 bg-gray-50 rounded-lg space-y-3">
                  <input
                    type="text"
                    placeholder="Entreprise"
                    value={exp.company}
                    onChange={(e) => handleInputChange(e, 'experience', idx, 'company')}
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <div className="grid grid-cols-2 gap-3">
                    <input
                      type="text"
                      placeholder="Poste"
                      value={exp.position}
                      onChange={(e) => handleInputChange(e, 'experience', idx, 'position')}
                      className="px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    />
                    <input
                      type="text"
                      placeholder="2020 - 2023"
                      value={exp.period}
                      onChange={(e) => handleInputChange(e, 'experience', idx, 'period')}
                      className="px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                  <textarea
                    placeholder="Réalisations et responsabilités"
                    value={exp.description}
                    onChange={(e) => handleInputChange(e, 'experience', idx, 'description')}
                    rows="2"
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                </div>
              ))}
            </div>

            {/* Formation */}
            <div className="space-y-4">
              <div className="flex justify-between items-center">
                <h3 className="font-semibold text-lg text-gray-900">Formation</h3>
                <button onClick={addEducation} className="text-blue-600 text-sm font-semibold hover:text-blue-700">
                  + Ajouter
                </button>
              </div>
              {formData.education.map((edu, idx) => (
                <div key={idx} className="p-4 bg-gray-50 rounded-lg space-y-3">
                  <input
                    type="text"
                    placeholder="École / Université"
                    value={edu.school}
                    onChange={(e) => handleInputChange(e, 'education', idx, 'school')}
                    className="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                  />
                  <div className="grid grid-cols-2 gap-3">
                    <input
                      type="text"
                      placeholder="Diplôme"
                      value={edu.degree}
                      onChange={(e) => handleInputChange(e, 'education', idx, 'degree')}
                      className="px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    />
                    <input
                      type="text"
                      placeholder="Année"
                      value={edu.year}
                      onChange={(e) => handleInputChange(e, 'education', idx, 'year')}
                      className="px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                </div>
              ))}
            </div>

            {/* Compétences */}
            <div className="space-y-4">
              <h3 className="font-semibold text-lg text-gray-900">Compétences</h3>
              <textarea
                name="skills"
                placeholder="JavaScript, React, Node.js, Python, etc."
                value={formData.skills}
                onChange={handleInputChange}
                rows="2"
                className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
              />
            </div>

            {/* Templates */}
            <div className="space-y-4">
              <h3 className="font-semibold text-lg text-gray-900">Choisir un template</h3>
              <div className="grid grid-cols-3 gap-3">
                {['modern', 'classic', 'minimal'].map((t) => (
                  <button
                    key={t}
                    onClick={() => setTemplate(t)}
                    className={`p-4 border-2 rounded-lg transition ${
                      template === t 
                        ? 'border-blue-600 bg-blue-50' 
                        : 'border-gray-200 hover:border-gray-300'
                    }`}
                  >
                    <div className="w-full h-24 bg-gradient-to-br from-gray-100 to-gray-200 rounded mb-2"></div>
                    <p className="text-sm font-medium capitalize">{t}</p>
                    {!isPremium && t !== 'modern' && (
                      <span className="text-xs text-purple-600 font-semibold">Premium</span>
                    )}
                  </button>
                ))}
              </div>
            </div>
          </div>

          {/* Prévisualisation */}
          <div className="lg:sticky lg:top-8 h-fit">
            <div className="bg-white rounded-xl shadow-lg p-8 space-y-6">
              <div className="flex justify-between items-center">
                <h3 className="text-xl font-bold text-gray-900">Aperçu</h3>
                <button
                  onClick={handleDownload}
                  className="bg-gradient-to-r from-blue-600 to-purple-600 text-white px-6 py-3 rounded-lg font-semibold hover:shadow-lg transition flex items-center gap-2"
                >
                  <Download className="w-5 h-5" />
                  Télécharger PDF
                </button>
              </div>

              <div className="border-2 border-gray-200 rounded-lg p-8 bg-white" style={{ minHeight: '600px' }}>
                {/* En-tête CV */}
                <div className="text-center mb-6 pb-6 border-b-2 border-blue-600">
                  <h1 className="text-3xl font-bold text-gray-900 mb-2">
                    {formData.fullName || 'Votre Nom'}
                  </h1>
                  <p className="text-xl text-blue-600 mb-3">
                    {formData.title || 'Titre Professionnel'}
                  </p>
                  <p className="text-sm text-gray-600">
                    {formData.email || 'email@exemple.com'} • {formData.phone || '+33 6 00 00 00 00'} • {formData.location || 'Ville, Pays'}
                  </p>
                </div>

                {/* Résumé */}
                {formData.summary && (
                  <div className="mb-6">
                    <h2 className="text-lg font-bold text-gray-900 mb-2 uppercase tracking-wide">Profil</h2>
                    <p className="text-sm text-gray-700 leading-relaxed">{formData.summary}</p>
                  </div>
                )}

                {/* Expérience */}
                {formData.experience.some(e => e.company) && (
                  <div className="mb-6">
                    <h2 className="text-lg font-bold text-gray-900 mb-3 uppercase tracking-wide">Expérience</h2>
                    {formData.experience.map((exp, idx) => exp.company && (
                      <div key={idx} className="mb-4">
                        <div className="flex justify-between items-start mb-1">
                          <h3 className="font-bold text-gray-900">{exp.position || 'Poste'}</h3>
                          <span className="text-sm text-gray-600">{exp.period}</span>
                        </div>
                        <p className="text-sm text-blue-600 font-semibold mb-2">{exp.company}</p>
                        <p className="text-sm text-gray-700">{exp.description}</p>
                      </div>
                    ))}
                  </div>
                )}

                {/* Formation */}
                {formData.education.some(e => e.school) && (
                  <div className="mb-6">
                    <h2 className="text-lg font-bold text-gray-900 mb-3 uppercase tracking-wide">Formation</h2>
                    {formData.education.map((edu, idx) => edu.school && (
                      <div key={idx} className="mb-3">
                        <div className="flex justify-between items-start">
                          <div>
                            <h3 className="font-bold text-gray-900">{edu.degree || 'Diplôme'}</h3>
                            <p className="text-sm text-blue-600">{edu.school}</p>
                          </div>
                          <span className="text-sm text-gray-600">{edu.year}</span>
                        </div>
                      </div>
                    ))}
                  </div>
                )}

                {/* Compétences */}
                {formData.skills && (
                  <div>
                    <h2 className="text-lg font-bold text-gray-900 mb-2 uppercase tracking-wide">Compétences</h2>
                    <p className="text-sm text-gray-700">{formData.skills}</p>
                  </div>
                )}
              </div>
            </div>
          </div>
        </div>
      </div>

      {/* Paywall Modal */}
      {showPaywall && (
        <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
          <div className="bg-white rounded-2xl max-w-md w-full p-8 relative">
            <button 
              onClick={() => setShowPaywall(false)}
              className="absolute top-4 right-4 text-gray-400 hover:text-gray-600"
            >
              ✕
            </button>
            
            <div className="text-center mb-6">
              <div className="w-16 h-16 bg-gradient-to-r from-blue-600 to-purple-600 rounded-full flex items-center justify-center mx-auto mb-4">
                <Zap className="w-8 h-8 text-white" />
              </div>
              <h2 className="text-2xl font-bold text-gray-900 mb-2">Passez Premium</h2>
              <p className="text-gray-600">Débloquez tous les templates et téléchargements illimités</p>
            </div>

            <div className="bg-gradient-to-br from-blue-50 to-purple-50 rounded-xl p-6 mb-6">
              <div className="flex items-center justify-between mb-4">
                <span className="text-3xl font-bold text-gray-900">15€</span>
                <span className="text-sm text-gray-600">paiement unique</span>
              </div>
              
              <div className="space-y-3">
                {[
                  'Téléchargements illimités',
                  'Tous les templates premium',
                  'Export PDF haute qualité',
                  'Optimisation ATS garantie',
                  'Mises à jour gratuites'
                ].map((feature, idx) => (
                  <div key={idx} className="flex items-center gap-3">
                    <Check className="w-5 h-5 text-green-600 flex-shrink-0" />
                    <span className="text-sm text-gray-700">{feature}</span>
                  </div>
                ))}
              </div>
            </div>

            <button
              onClick={handleUpgrade}
              className="w-full bg-gradient-to-r from-blue-600 to-purple-600 text-white py-4 rounded-lg font-bold text-lg hover:shadow-xl transition"
            >
              Débloquer maintenant - 15€
            </button>
            
            <p className="text-xs text-gray-500 text-center mt-4">
              Paiement sécurisé par Stripe • Garantie satisfait ou remboursé 30 jours
            </p>
          </div>
        </div>
      )}
    </div>
  );
}
